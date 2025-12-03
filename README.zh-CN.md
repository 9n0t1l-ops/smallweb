# Kagi Small Web

Kagi Small Web 是由 [Kagi](https://kagi.com) 发起的一个项目。

Kagi 的使命是让网络更具人性化，而这个项目的建立旨在帮助展示来自小网络的最新内容 - 那些在传统搜索引擎中通常一闪而过的人物和故事。更多信息请阅读[公告博文](https://blog.kagi.com/small-web)。

## 重要信息

- [Kagi 搜索引擎](https://kagi.com)在搜索结果中会为相关查询展示来自小网络的文章。

- 试试 [Kagi Small Web](https://kagi.com/smallweb) 网站。

- 你也可以使用 [RSS 订阅源](https://kagi.com/api/v1/smallweb/feed)，或通过更广泛的 [Kagi News Enrichment API](https://help.kagi.com/kagi/api/enrich.html) 访问这些内容。

- 还有一个包含所有网站的 [OPML 文件](https://kagi.com/smallweb/opml)。

## 项目功能

Kagi Small Web 是一个内容聚合平台，用于策展和展示来自"小网络"的内容 - 包括个人博客、独立 YouTube 频道和网络漫画。该系统作为一个 Flask Web 应用运行，带有后台订阅源处理功能。

### 核心功能

**内容发现**
- **随机发现**：从精选订阅源中随机推荐内容
- **多种内容类型**：博客（`?mode=0`）、YouTube 视频（`?yt`）、欣赏内容（`?app`）、GitHub 项目（`?gh`）、漫画（`?comic`）
- **全文搜索**：跨标题、作者和描述的搜索功能
- **Iframe 嵌入**：无缝的内容查看体验

**用户互动功能**
- **表情反应**：14 种表情类型，每个 URL 最多可添加 3 个反应
- **个人笔记**：为每个 URL 添加带时间戳的注释
- **内容举报**：社区举报系统
- **订阅源生成**：自动生成"欣赏内容"Atom 订阅源和 OPML 导出

**后台处理**
- 使用 APScheduler 每 5 分钟更新一次订阅源
- 从 Kagi 的 Small Web API 获取内容
- 自动过滤 YouTube Shorts
- 漫画图片检测
- 内存缓存以提高性能

### 项目架构

**主应用程序（`app/sw.py`）**
- Flask Web 服务器，提供来自精选订阅源的随机文章
- 后台订阅源更新（每 5 分钟一次）
- 用户交互功能：表情反应、笔记、内容举报
- 多种内容模式支持

**订阅源管理系统**
- `smallweb.txt`：个人博客 RSS/Atom 订阅源（约数千条）
- `smallyt.txt`：YouTube 频道订阅源（有订阅者数和发布频率限制）
- `smallcomic.txt`：独立网络漫画订阅源
- `yt_rejected.txt`：被拒绝的 YouTube 频道列表（供参考）

**数据持久化**
- `data/favorites.pkl`：用户表情反应，每个 URL 存储为 OrderedDict
- `data/notes.pkl`：每个 URL 的用户笔记及时间戳
- `data/flagged_content.pkl`：内容举报计数

## 网站展示内容的标准

如果博客被包含在小网络订阅源列表中（这意味着它的内容是英文的，具有信息性/教育性，且不试图销售任何东西），我们会检查以下两点以决定是否在网站上展示：

- 博客有最新的文章（< 7 天）
- 网站可以在 iframe 中显示

## 添加网站或频道到列表的指南

添加新的个人博客 RSS 订阅源到列表。规则：

- **除非你提交 2 个其他不是你的网站（且不在列表中），否则不要提交你自己的网站。**
- 找到并提交网站的 RSS 订阅源。放置时保持文件排序。
- 内容必须是英文的（目前不接受其他语言）。
- 不得包含非法或 NSFW 内容。
- 不得包含自动生成、LLM 生成或垃圾内容。
- 只能提交个人博客。
- 博客必须有最新的文章，不得超过 12 个月，以满足时效性标准。
- 网站不得包含任何形式的广告或未公开的联盟链接。
- 网站不得有新闻通讯注册弹窗（也不接受 Substack 网站）。
- YouTube 频道每周发布次数不得超过两次。
- YouTube 频道订阅者数必须少于 400,000。

对于漫画：
- 必须是独立创作的艺术作品（不接受 AI 生成的内容）
- RSS 订阅源必须在源中显示完整的漫画
- 不接受商业联合漫画

[添加网站 RSS 订阅源](https://github.com/kagisearch/smallweb/edit/main/smallweb.txt)

提示：要从 YouTube 频道提取 RSS 链接，可以使用[此工具](https://youtube-rss-nu.vercel.app/)。

[添加 YouTube 频道 RSS 订阅源](https://github.com/kagisearch/smallweb/edit/main/smallyt.txt)

[添加漫画 RSS 订阅源](https://github.com/kagisearch/smallweb/edit/main/smallcomic.txt)

## 移除网站或频道

在以下情况下移除网站：

- 不符合上述指南
- 在移除请求中，说明违反了哪条指南

点击"移除网站"将在新标签页中编辑小网络列表，在那里你可以找到并移除相关网站订阅源。确保在注释中添加移除原因。

[移除网站](https://github.com/kagisearch/smallweb/edit/main/smallweb.txt)

[移除频道](https://github.com/kagisearch/smallweb/edit/main/smallt.txt)

## Small Web 徽章：真实创作的标志

Small Web 计划的成员可以在他们的网站上展示徽章，以表明自己是致力于真实、以人为本内容社区的一部分。

![Small Web Seal](https://kagifeedback.org/assets/files/2025-11-27/1764250797-487602-80x15-1.png)

![Small Web Seal](https://kagifeedback.org/assets/files/2025-11-27/1764250950-635837-80x15-2.png)

![Small Web Seal](https://kagifeedback.org/assets/files/2025-11-27/1764250973-708369-88x31-2.gif)

![Small Web Seal](https://kagifeedback.org/assets/files/2025-11-27/1764250993-634450-88x31-2.png)

![Small Web Seal](https://kagifeedback.org/assets/files/2025-11-27/1764251011-383809-88x31-3.jpg)

![Small Web Seal](https://kagifeedback.org/assets/files/2025-11-27/1764251027-352511-88x31-4.gif)

![Small Web Seal](https://kagifeedback.org/assets/files/2025-11-27/1764251045-794944-88x31-4.png)

## Small Web 是美好的

什么是 Small Web？推荐阅读：

- https://neustadt.fr/essays/the-small-web/
- https://benhoyt.com/writings/the-small-web-is-beautiful/
- https://smallweb.page/why
- https://ar.al/2020/08/07/what-is-the-small-web/
- https://news.ycombinator.com/item?id=29768197

## 项目信息

[smallweb.txt](https://github.com/kagisearch/smallweb/blob/main/smallweb.txt) - 包含已索引博客的订阅源

[smallyt.txt](https://github.com/kagisearch/smallweb/blob/main/smallyt.txt) - 包含已索引 YouTube 频道的订阅源

[smallcomic.txt](https://github.com/kagisearch/smallweb/blob/main/smallcomic.txt) - 包含已索引独立漫画的订阅源

[yt_rejected.txt](https://github.com/kagisearch/smallweb/blob/main/yt_rejected.txt) - 包含被审查（以自动方式）并拒绝的 YouTube 频道列表

app/ - 为 Kagi Small Web 网站提供动力的应用程序

## 来源

### Small Web

Small Web 博客的原始列表是从各种来源汇编而来，包括：

- https://github.com/outcoldman/hackernews-personal-blogs
- https://news.ycombinator.com/item?id=22273224
- https://news.ycombinator.com/item?id=15154903
- https://news.ycombinator.com/item?id=30245247
- https://news.ycombinator.com/item?id=29758396
- https://news.ycombinator.com/item?id=27302195
- https://github.com/rushter/data-science-blogs
- https://github.com/kilimchoi/engineering-blogs#-individuals
- https://github.com/ysfelouardi/awesome-personal-blogs?search=1
- https://ooh.directory/blogs/personal/
- https://indieblog.page/all
- https://biglist.terraaeon.com
- https://tech-blogs.dev
- https://hn-blogs.kronis.dev/all-blogs.html
- https://dm.hn
- https://uses.tech
- https://nownownow.com
- https://personalsit.es

### YouTube 频道

YouTube 频道的种子列表是从以下 HN 讨论中汇编而来：

- https://news.ycombinator.com/item?id=32220192
- https://news.ycombinator.com/item?id=25647657
- https://news.ycombinator.com/item?id=32378309
- https://news.ycombinator.com/item?id=20385679
- https://news.ycombinator.com/item?id=24374979
- https://news.ycombinator.com/item?id=24589474
- https://news.ycombinator.com/item?id=24671019
- https://news.ycombinator.com/item?id=35120777
- https://news.ycombinator.com/item?id=12702651
- https://news.ycombinator.com/item?id=17202615
- https://news.ycombinator.com/item?id=29666539

### 有用的命令

显示重复的域名：
```bash
awk -F/ '{print $3}' smallweb.txt | sort | uniq -d | while read domain; do echo "$domain"; grep "$domain" smallweb.txt; echo ""; done
```

## 开发与维护

详细的开发和部署信息，请参阅：
- [DEPLOY.zh-CN.md](./DEPLOY.zh-CN.md) - 中文部署文档
- [CLAUDE.md](./CLAUDE.md) - 开发者指南（英文）

## 许可证

请查看 [LICENSE](./LICENSE) 文件了解许可证信息。
