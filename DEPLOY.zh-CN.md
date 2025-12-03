# Kagi Small Web 部署文档

本文档提供 Kagi Small Web 项目的详细部署指南，包括本地开发、Docker 部署和 Google Cloud Run 生产环境部署。

## 目录

- [系统要求](#系统要求)
- [本地开发环境部署](#本地开发环境部署)
- [Docker 部署](#docker-部署)
- [Google Cloud Run 生产环境部署](#google-cloud-run-生产环境部署)
- [维护操作](#维护操作)
- [环境变量说明](#环境变量说明)
- [数据持久化](#数据持久化)
- [故障排查](#故障排查)

## 系统要求

### 基础要求

- **Python**: 3.11 或更高版本
- **操作系统**: Linux (推荐 Ubuntu/Debian) 或 macOS
- **内存**: 最低 1GB RAM（生产环境推荐 2GB）
- **存储**: 最低 2GB 可用空间

### 依赖工具

- Git
- pip（Python 包管理器）
- Docker（用于容器化部署）
- Google Cloud SDK（用于 Cloud Run 部署）

## 本地开发环境部署

### 1. 克隆仓库

```bash
git clone https://github.com/kagisearch/smallweb.git
cd smallweb
```

### 2. 安装 Python 依赖

```bash
# 创建虚拟环境（可选但推荐）
python3 -m venv venv
source venv/bin/activate  # Linux/macOS
# 或在 Windows 上: venv\Scripts\activate

# 安装依赖
pip install -r app/requirements.txt
```

### 3. 启动应用

#### 使用 Gunicorn（推荐）

```bash
cd app
gunicorn --workers 1 --threads 4 sw:app
```

应用将在 `http://127.0.0.1:8000` 上运行。

#### 使用 Flask 开发服务器

```bash
cd app
export FLASK_APP=sw.py
export FLASK_ENV=development
flask run
```

应用将在 `http://127.0.0.1:5000` 上运行。

### 4. 访问应用

打开浏览器访问：
- 主页（博客模式）: `http://127.0.0.1:8000/`
- YouTube 模式: `http://127.0.0.1:8000/?yt`
- 欣赏内容: `http://127.0.0.1:8000/?app`
- GitHub 项目: `http://127.0.0.1:8000/?gh`
- 漫画模式: `http://127.0.0.1:8000/?comic`

## Docker 部署

Docker 部署适用于开发测试和生产环境，提供更好的隔离性和可移植性。

### 1. 构建 Docker 镜像

```bash
docker build -t smallweb .
```

### 2. 运行容器

#### 基础运行

```bash
docker run -p 8080:8080 smallweb
```

应用将在 `http://localhost:8080` 上运行。

#### 带数据持久化运行

```bash
# 创建本地数据目录
mkdir -p $(pwd)/data

# 运行容器并挂载数据卷
docker run -p 8080:8080 \
  -v $(pwd)/data:/app/data \
  smallweb
```

#### 使用自定义环境变量

```bash
docker run -p 8080:8080 \
  -e URL_PREFIX=/smallweb \
  -e PORT=8080 \
  -v $(pwd)/data:/app/data \
  smallweb
```

### 3. Docker Compose（可选）

创建 `docker-compose.yml` 文件：

```yaml
version: '3.8'

services:
  smallweb:
    build: .
    ports:
      - "8080:8080"
    environment:
      - URL_PREFIX=/smallweb
      - PORT=8080
    volumes:
      - ./data:/app/data
    restart: unless-stopped
```

运行：

```bash
docker-compose up -d
```

停止：

```bash
docker-compose down
```

## Google Cloud Run 生产环境部署

### 前置准备

#### 1. 安装 Google Cloud SDK

```bash
# 在 Linux/macOS 上
curl https://sdk.cloud.google.com | bash
exec -l $SHELL

# 初始化 gcloud
gcloud init
```

#### 2. 设置项目变量

```bash
export PROJECT_ID="your-gcp-project-id"
export REGION="us-central1"
export ARTIFACT_REGISTRY_REPO="smallweb-repo"
export SERVICE_ACCOUNT="smallweb@${PROJECT_ID}.iam.gserviceaccount.com"
export BUCKET_NAME="kagi-us-central1-smallweb"
```

#### 3. 启用必要的 API

```bash
gcloud services enable \
  cloudbuild.googleapis.com \
  run.googleapis.com \
  artifactregistry.googleapis.com \
  storage.googleapis.com
```

### 创建基础设施

#### 1. 创建 Artifact Registry 仓库

```bash
gcloud artifacts repositories create ${ARTIFACT_REGISTRY_REPO} \
  --repository-format=docker \
  --location=${REGION} \
  --description="Docker repository for Kagi Small Web"
```

#### 2. 创建 GCS 存储桶

```bash
gcloud storage buckets create gs://${BUCKET_NAME} \
  --location=${REGION} \
  --uniform-bucket-level-access
```

#### 3. 创建服务账号

```bash
# 创建服务账号
gcloud iam service-accounts create smallweb \
  --display-name="Kagi Small Web Service Account"

# 授予 Storage Object Admin 权限（用于 gcsfuse）
gcloud projects add-iam-policy-binding ${PROJECT_ID} \
  --member="serviceAccount:${SERVICE_ACCOUNT}" \
  --role="roles/storage.objectAdmin"

# 授予 Secret Manager Secret Accessor 权限（如果使用 Secret Manager）
gcloud projects add-iam-policy-binding ${PROJECT_ID} \
  --member="serviceAccount:${SERVICE_ACCOUNT}" \
  --role="roles/secretmanager.secretAccessor"
```

#### 4. 创建 Secret（可选）

如果需要使用密钥来保护管理功能：

```bash
# 生成随机密钥
MOD_SECRET=$(openssl rand -base64 32)

# 创建 Secret
echo -n "${MOD_SECRET}" | gcloud secrets create smallweb-mod-secret-key \
  --data-file=- \
  --replication-policy="automatic"
```

### 使用 Cloud Build 部署

#### 1. 配置 Cloud Build

确保 `cloudbuild.yaml` 文件存在并配置正确（项目已包含此文件）。

#### 2. 提交构建

```bash
gcloud builds submit \
  --config=cloudbuild.yaml \
  --substitutions=_ARTIFACT_REGISTRY_REPO=${ARTIFACT_REGISTRY_REPO}
```

#### 3. 验证部署

```bash
# 获取服务 URL
gcloud run services describe smallweb \
  --region=${REGION} \
  --format='value(status.url)'

# 测试访问
curl -I $(gcloud run services describe smallweb --region=${REGION} --format='value(status.url)')
```

### 手动部署（不使用 Cloud Build）

#### 1. 构建并推送镜像

```bash
# 配置 Docker 认证
gcloud auth configure-docker ${REGION}-docker.pkg.dev

# 构建镜像
docker build -t ${REGION}-docker.pkg.dev/${PROJECT_ID}/${ARTIFACT_REGISTRY_REPO}/smallweb:latest .

# 推送镜像
docker push ${REGION}-docker.pkg.dev/${PROJECT_ID}/${ARTIFACT_REGISTRY_REPO}/smallweb:latest
```

#### 2. 部署到 Cloud Run

```bash
gcloud run deploy smallweb \
  --image=${REGION}-docker.pkg.dev/${PROJECT_ID}/${ARTIFACT_REGISTRY_REPO}/smallweb:latest \
  --region=${REGION} \
  --allow-unauthenticated \
  --set-env-vars=URL_PREFIX=/smallweb,BUCKET=${BUCKET_NAME},MNT_DIR=/app/data \
  --update-secrets=MOD_SECRET_KEY=smallweb-mod-secret-key:latest \
  --service-account=${SERVICE_ACCOUNT} \
  --cpu=1 \
  --memory=1Gi \
  --min-instances=2 \
  --max-instances=4 \
  --timeout=300 \
  --concurrency=80
```

### 配置自定义域名（可选）

```bash
# 添加域名映射
gcloud run domain-mappings create \
  --service=smallweb \
  --domain=your-domain.com \
  --region=${REGION}

# 获取 DNS 记录配置
gcloud run domain-mappings describe \
  --domain=your-domain.com \
  --region=${REGION}
```

## 维护操作

### 订阅源爬取和更新

应用程序会自动每 5 分钟更新一次订阅源。如果需要手动爬取和更新订阅源列表：

#### 1. 爬取所有订阅源（耗时操作）

```bash
cd maintenance
./crawl.sh
```

**警告**: 这是一个耗时且资源密集的操作，会检查所有订阅源的可用性。

#### 2. 处理爬取结果

```bash
cd maintenance
./process.sh
```

此脚本会：
- 清理不可用的订阅源
- 检测重定向
- 移除 404 链接
- 更新订阅源文件

### 数据备份

#### 本地部署

```bash
# 备份数据目录
tar -czf smallweb-backup-$(date +%Y%m%d).tar.gz app/data/
```

#### Cloud Run 部署

```bash
# 备份 GCS 存储桶
gcloud storage cp -r gs://${BUCKET_NAME} ./backup/
```

### 日志查看

#### 本地部署

日志会输出到终端。使用以下命令重定向到文件：

```bash
gunicorn --workers 1 --threads 4 sw:app > app.log 2>&1
```

#### Cloud Run 部署

```bash
# 查看实时日志
gcloud run services logs tail smallweb --region=${REGION}

# 查看最近的日志
gcloud run services logs read smallweb --region=${REGION} --limit=100
```

### 更新部署

#### 使用 Cloud Build

```bash
gcloud builds submit --config=cloudbuild.yaml \
  --substitutions=_ARTIFACT_REGISTRY_REPO=${ARTIFACT_REGISTRY_REPO}
```

#### 手动更新

```bash
# 1. 构建新镜像
docker build -t ${REGION}-docker.pkg.dev/${PROJECT_ID}/${ARTIFACT_REGISTRY_REPO}/smallweb:latest .

# 2. 推送镜像
docker push ${REGION}-docker.pkg.dev/${PROJECT_ID}/${ARTIFACT_REGISTRY_REPO}/smallweb:latest

# 3. 更新服务
gcloud run services update smallweb \
  --image=${REGION}-docker.pkg.dev/${PROJECT_ID}/${ARTIFACT_REGISTRY_REPO}/smallweb:latest \
  --region=${REGION}
```

## 环境变量说明

| 变量名 | 默认值 | 说明 |
|--------|--------|------|
| `URL_PREFIX` | `/smallweb` | URL 路径前缀，用于反向代理部署 |
| `PORT` | `8080` | 应用监听端口 |
| `MNT_DIR` | `/app/data` | 数据目录挂载点 |
| `BUCKET` | `kagi-us-central1-smallweb` | GCS 存储桶名称（Cloud Run 部署） |
| `MOD_SECRET_KEY` | - | 管理功能密钥（通过 Secret Manager） |

### 设置环境变量

#### 本地开发

```bash
export URL_PREFIX=/smallweb
export PORT=8080
```

#### Docker

```bash
docker run -e URL_PREFIX=/smallweb -e PORT=8080 smallweb
```

#### Cloud Run

```bash
gcloud run services update smallweb \
  --set-env-vars=URL_PREFIX=/smallweb,PORT=8080 \
  --region=${REGION}
```

## 数据持久化

### 数据文件说明

应用使用 pickle 格式存储以下数据：

- **`data/favorites.pkl`**: 用户表情反应
  - 结构：`{url: OrderedDict({emoji: count})}`
  - 每个 URL 最多 3 个表情

- **`data/notes.pkl`**: 用户笔记
  - 结构：`{url: [(note_text, timestamp, note_id)]}`
  - 支持多条笔记

- **`data/flagged_content.pkl`**: 内容举报
  - 结构：`{url: count}`
  - 记录举报次数

### Cloud Run 数据持久化

Cloud Run 使用 gcsfuse 将 GCS 存储桶挂载为本地文件系统：

1. **gcsfuse** 在容器启动时挂载 GCS 存储桶
2. 应用读写 `/app/data` 目录
3. 数据自动同步到 GCS 存储桶
4. 跨实例共享数据

### 数据迁移

从本地迁移到 Cloud Run：

```bash
# 上传本地数据到 GCS
gcloud storage cp app/data/*.pkl gs://${BUCKET_NAME}/
```

从 Cloud Run 导出到本地：

```bash
# 下载数据
gcloud storage cp gs://${BUCKET_NAME}/*.pkl ./data/
```

## 故障排查

### 常见问题

#### 1. 端口已被占用

**症状**: `Address already in use` 错误

**解决方案**:

```bash
# 查找占用端口的进程
lsof -i :8080

# 终止进程
kill -9 <PID>

# 或使用不同端口
gunicorn --bind 0.0.0.0:8081 --workers 1 --threads 4 sw:app
```

#### 2. 依赖安装失败

**症状**: `pip install` 报错

**解决方案**:

```bash
# 升级 pip
pip install --upgrade pip

# 清除缓存重新安装
pip cache purge
pip install -r app/requirements.txt
```

#### 3. gcsfuse 挂载失败（Cloud Run）

**症状**: 容器启动失败，日志显示 gcsfuse 错误

**解决方案**:

```bash
# 检查服务账号权限
gcloud projects get-iam-policy ${PROJECT_ID} \
  --flatten="bindings[].members" \
  --filter="bindings.members:serviceAccount:${SERVICE_ACCOUNT}"

# 添加缺失权限
gcloud projects add-iam-policy-binding ${PROJECT_ID} \
  --member="serviceAccount:${SERVICE_ACCOUNT}" \
  --role="roles/storage.objectAdmin"
```

#### 4. 订阅源更新失败

**症状**: 缓存为空或内容未更新

**解决方案**:

```bash
# 检查 API 可访问性
curl -I https://kagi.com/api/v1/smallweb/feed/

# 查看应用日志
# 本地: 检查终端输出
# Cloud Run: gcloud run services logs tail smallweb
```

#### 5. 内存不足

**症状**: 应用崩溃或 OOM 错误

**解决方案**:

```bash
# Cloud Run 增加内存限制
gcloud run services update smallweb \
  --memory=2Gi \
  --region=${REGION}

# Docker 增加内存限制
docker run -m 2g -p 8080:8080 smallweb
```

### 调试模式

启用详细日志输出：

```bash
# 本地开发
export FLASK_ENV=development
export FLASK_DEBUG=1
python app/sw.py

# Gunicorn 详细日志
gunicorn --log-level debug --workers 1 --threads 4 sw:app
```

### 性能监控

#### 本地监控

```bash
# 监控进程资源使用
top -p $(pgrep -f gunicorn)

# 监控端口连接
netstat -an | grep :8080
```

#### Cloud Run 监控

使用 Google Cloud Console:
1. 导航到 Cloud Run > smallweb
2. 查看"指标"标签
3. 监控：
   - 请求数
   - 延迟
   - CPU 利用率
   - 内存使用
   - 实例数

### 健康检查

```bash
# 检查应用是否响应
curl -I http://localhost:8080/

# 检查订阅源 API
curl https://kagi.com/api/v1/smallweb/feed/ | head -n 20

# 检查 OPML 导出
curl http://localhost:8080/opml

# 检查 Atom 订阅源
curl http://localhost:8080/appreciated
```

## 安全最佳实践

### 1. Secret 管理

不要在代码或环境变量中硬编码敏感信息：

```bash
# 使用 Secret Manager
gcloud secrets create my-secret --data-file=secret.txt

# 在 Cloud Run 中引用
gcloud run services update smallweb \
  --update-secrets=SECRET_NAME=my-secret:latest
```

### 2. 网络安全

```bash
# 限制入站流量（Cloud Run 自动处理）
# 使用 Cloud Armor（可选）
gcloud compute security-policies create smallweb-policy

# 添加 DDoS 保护规则
gcloud compute security-policies rules create 1000 \
  --security-policy=smallweb-policy \
  --expression="origin.region_code == 'CN'" \
  --action=deny-403
```

### 3. 定期更新

```bash
# 更新 Python 依赖
pip list --outdated
pip install --upgrade -r app/requirements.txt

# 重新构建 Docker 镜像
docker build --no-cache -t smallweb .
```

## 扩展和优化

### 水平扩展

```bash
# 增加最大实例数
gcloud run services update smallweb \
  --max-instances=10 \
  --region=${REGION}
```

### 冷启动优化

```bash
# 增加最小实例数（保持实例热启动）
gcloud run services update smallweb \
  --min-instances=2 \
  --region=${REGION}
```

### 缓存优化

应用已实现内存缓存，每 5 分钟自动更新。如需调整：

编辑 `app/sw.py` 中的调度器配置：

```python
scheduler.add_job(update_all, "interval", minutes=10)  # 改为 10 分钟
```

## 参考资源

- [Flask 官方文档](https://flask.palletsprojects.com/)
- [Gunicorn 官方文档](https://docs.gunicorn.org/)
- [Google Cloud Run 文档](https://cloud.google.com/run/docs)
- [gcsfuse 文档](https://github.com/GoogleCloudPlatform/gcsfuse)
- [Kagi Small Web 公告](https://blog.kagi.com/small-web)

## 获取帮助

如果遇到问题：

1. 查看应用日志
2. 检查本文档的故障排查部分
3. 访问 [GitHub Issues](https://github.com/kagisearch/smallweb/issues)
4. 参考 [Kagi 帮助中心](https://help.kagi.com/)

## 贡献

欢迎贡献！请参阅项目的 README.md 了解贡献指南。

## 许可证

请查看项目的 LICENSE 文件了解许可证信息。
