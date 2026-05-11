# GitHub 开源项目推荐 — 标注任务候选

根据 task.md 的标注要求和需求量1示例作业表中的项目风格筛选。

---

## 要求A：高 Star 项目（10个）

筛选标准：star > 500、2024-2026 年活跃、自包含（不依赖外网接口）、可在 Docker 中本地复现、功能丰富可支撑 5-20 条多样化任务。

### 1. halo-dev/halo ⭐38,300 — Java 博客/CMS 平台

- 仓库：https://github.com/halo-dev/halo
- 技术栈：Java (Spring Boot 4/WebFlux) + Vue 3 + TypeScript + Pinia
- 数据库：H2(内嵌)/MySQL/PostgreSQL
- 特点：国内最知名的 Java 开源博客系统，插件架构，H2 模式零外部依赖即可运行，Docker 一条命令部署。功能覆盖文章/评论/附件/主题/插件/RBAC/全文搜索/通知十个模块。
- 任务方向：代码分析、功能迭代（定时发布、评论审核）、Bug 修复（主题兼容）、测试补全、Dockerfile 编写

### 2. gzydong/LumenIM ⭐1,600 — Go + Vue3 即时通讯

- 仓库：后端 https://github.com/gzydong/go-chat ｜ 前端 https://github.com/gzydong/LumenIM
- 技术栈：Go + Vue 3 + Naive UI + WebSocket + MySQL + Redis + MinIO
- 特点：模块化架构（HTTP/WebSocket/队列/定时任务四服务），私聊/群聊/消息管理/群投票/个人笔记，前端现代化（Vue 3 + Vite 5），与示例中 go-gin-chat 差异化明显。
- 任务方向：消息已读状态、表情包功能、WebSocket 重连、统一序列化格式、Docker Compose 编排

### 3. wagtail/wagtail ⭐18,500 — Python/Django CMS

- 仓库：https://github.com/wagtail/wagtail
- 技术栈：Python (Django 5.x) + React + PostgreSQL/SQLite
- 特点：Python 生态最流行 CMS，被 NASA/Google/Mozilla 使用。StreamField 灵活编辑、多语言、Headless API、表单构建器、A/B 测试。SQLite 模式零配置启动。
- 任务方向：自定义页面类型、工作流设计、搜索优化、REST API 扩展、测试用例编写

### 4. go-shiori/shiori ⭐8,755 — Go 书签管理器

- 仓库：https://github.com/go-shiori/shiori
- 技术栈：Go + SQLite/MySQL + Web UI
- 特点：简洁自包含的书签管理应用，支持网页归档、导入导出、CLI + Web UI、Docker 部署，SQLite 模式免外部数据库。
- 任务方向：标签批量操作、全文搜索增强、导入格式扩展、API 文档完善、前端 UI 优化

### 5. sissbruecker/linkding ⭐7,418 — Python 书签管理器

- 仓库：https://github.com/sissbruecker/linkding
- 技术栈：Python (Django) + SQLite/PostgreSQL
- 特点：极简快速的书签管理，标签系统、批量编辑、归档、SSO/OIDC、浏览器扩展、PWA。单 Docker 容器即可运行。
- 任务方向：标签自动建议、书签查重、暗色模式、快照归档、REST API 扩展

### 6. jordanknott/taskcafe ⭐5,186 — Go 看板项目管理

- 仓库：https://github.com/jordanknott/taskcafe
- 技术栈：Go + TypeScript (React) + PostgreSQL + GraphQL
- 特点：Asana/Jira 开源替代，看板视图、任务分配、标签筛选、GraphQL API，Docker Compose 一键部署，单二进制后端。
- 任务方向：自定义字段、批量操作、日历视图、邮件通知、性能优化

### 7. thomiceli/opengist ⭐2,791 — Go 代码片段管理

- 仓库：https://github.com/thomiceli/opengist
- 技术栈：Go + Git 存储（免数据库）
- 特点：GitHub Gist 替代品，代码高亮、SSH/HTTP Git 操作、OAuth2、Docker 单容器部署。零外部数据库依赖，基于文件系统。
- 任务方向：代码搜索优化、嵌入 snippet、API 密钥管理、前端主题、管理面板

### 8. rafalp/Misago ⭐2,700 — Python/Django 论坛

- 仓库：https://github.com/rafalp/Misago
- 技术栈：Python (Django) + React/HTMX + PostgreSQL
- 特点：功能完整的 Django 论坛系统，用户档案、私信、管理面板、OAuth2、实时通知。Docker Compose 部署。
- 任务方向：举报审核流程、表情回应、用户勋章、帖子草稿、全文搜索

### 9. EdiWang/Moonglade ⭐800+ — C#/.NET 博客

- 仓库：https://github.com/EdiWang/Moonglade
- 技术栈：C# (ASP.NET Core) + Azure SQL/SQLite + Bootstrap
- 特点：Microsoft MVP 维护的超十年项目，功能丰富的博客引擎。支持多语言、全文搜索、RSS/Atom、主题切换。
- 任务方向：Markdown 编辑器增强、评论系统、图片压缩、SEO 优化、Docker 镜像

### 10. southclaws/storyden — Go 论坛+Wiki

- 仓库：https://github.com/southclaws/storyden
- 技术栈：Go + Next.js/TypeScript + PostgreSQL/SQLite
- 特点：Reddit 式线程 + Notion 式 Wiki 页面，WebSocket 实时更新，OAuth2/Passkey 认证，40MB Docker 镜像，MIT 协议。
- 任务方向：权限系统定制、Widget 组件、消息通知、主题系统、全文搜索增强

---

## 要求B：低 Star 项目（10个，star < 20）

筛选标准：star < 20、2024-2026 年创建或更新、是完整应用（非框架/模板）、自包含、可在 Docker 中本地运行、代码结构能支撑 5 条以上任务。

### 1. HASANALI117/real-time-forum ⭐~3 — Go 实时论坛+聊天

- 仓库：https://github.com/HASANALI117/real-time-forum
- 技术栈：Go + Vanilla JS + WebSocket + SQLite + Tailwind CSS
- 特点：单页全栈论坛，支持帖子管理 + 实时私聊，bcrypt 认证，Docker 部署，代码量适中适合标注。
- 任务方向：帖子分类、表情回应、用户头像、未读消息计数、前端响应式优化

### 2. ekaputra07/go-retro ⭐1 — Go 看板+实时协作

- 仓库：https://github.com/ekaputra07/go-retro
- 技术栈：Go + AlpineJS + Tailwind + WebSocket + SQLite
- 特点：Retro/Kanban 看板，实时在线用户显示、计时器、卡片拖拽和表情回应。2024.12 创建，2025.03 更新，Dockerfile 完备。
- 任务方向：看板列自定义、数据导出 CSV、投票功能、暗色模式、用户认证

### 3. PavloMatveiev/Todo-App-project-FastAPI-React-Docker ⭐~5 — Python 全栈 Todo

- 仓库：https://github.com/PavloMatveiev/Todo-App-project-FastAPI-React-Docker-Tailwind-PostgreSQL-PGAdmin
- 技术栈：Python (FastAPI) + React + Tailwind + PostgreSQL + Nginx + JWT
- 特点：标准的全栈 Todo 应用，前后端分离，JWT 认证带角色（admin/user），Docker Compose + Nginx 反向代理，架构清晰。
- 任务方向：任务优先级、截止日期提醒、标签分类、批量操作、用户仪表盘

### 4. florimondmanca/realchat ⭐1 — Go+Svelte 实时聊天室

- 仓库：https://github.com/florimondmanca/realchat
- 技术栈：Go + Svelte + WebSocket/SocketIO
- 特点：轻量实时聊天室，前后端分离，Go WebSocket 服务 + Svelte 前端，适合作为聊天类任务的基础项目。
- 任务方向：房间管理、消息历史持久化、用户名注册、表情支持、打字状态提示

### 5. ashish0kumar/taskly ⭐0 — Go CLI 看板

- 仓库：https://github.com/ashish0kumar/taskly
- 技术栈：Go + Cobra + Bubble Tea + SQLite + Lip Gloss
- 特点：终端 Kanban 看板，CLI 交互，Bubble Tea TUI 框架，SQLite 本地持久化，Go 标准项目结构。2024.11 创建。
- 任务方向：看板导出、多面板支持、快捷键自定义、搜索过滤、测试覆盖

### 6. d-a-s-h-o/bin404 ⭐0 — Go 代码片段分享

- 仓库：https://github.com/d-a-s-h-o/bin404
- 技术栈：Go + Docker
- 特点：私有代码片段分享 + 文件上传，语法高亮，Docker 单容器部署。适合作为 pastebin 类项目标注。
- 任务方向：密码保护、过期时间设置、API 接口、前端美化、语法高亮扩展

### 7. Youhanna1/simple-kanban-11 ⭐0 — Python 看板

- 仓库：https://github.com/Youhanna1/simple-kanban-11
- 技术栈：Python (FastAPI) + PostgreSQL + Docker + WebSocket
- 特点：自托管看板，拖拽卡片、史诗/用户故事规划、燃尽图、冲刺跟踪、OAuth2/JWT。功能完整度较高。
- 任务方向：甘特图视图、工时统计、导出报告、Webhook 通知、权限细化

### 8. kajaldeore04/realtime-chat-app ⭐0 — MERN 实时聊天

- 仓库：https://github.com/kajaldeore04/realtime-chat-app
- 技术栈：MongoDB + Express + React + Node.js + Socket.io + TailwindCSS + Zustand
- 特点：精美全栈聊天应用，JWT 认证、在线状态、全局状态管理、错误处理完善。2024.11 创建。
- 任务方向：群聊功能、消息搜索、文件分享、语音消息 UI、移动端适配

### 9. binayakshree/blog-app ⭐1 — React+Hono 博客

- 仓库：https://github.com/binayakshree/blog-app
- 技术栈：React + Vite + TypeScript + Redux Toolkit + Hono + Cloudflare Workers + Prisma + NeonDB
- 特点：全栈博客，Google OAuth、管理面板、评论系统、React Quill 富文本编辑器、图片上传、移动端响应式。2024.08 创建。
- 任务方向：文章草稿功能、分类标签、搜索功能、SEO 元标签、Markdown 导入

### 10. SkyLee424/Blue-Bell ⭐~10 — Go 论坛后端

- 仓库：https://github.com/SkyLee424/Blue-Bell
- 技术栈：Go (Gin) + MySQL + Redis + ElasticSearch + Kafka + Bleve
- 特点：高性能 Go 论坛后端，雪花算法 ID 生成、JWT 认证、全文搜索（Bleve+ES）、消息队列、Swagger 文档。2024 年持续优化 QPS。
- 任务方向：前端界面开发、Docker Compose 编排、单元测试、性能压测脚本、API 限流

---

## 选型建议

### 要求A 推荐优先级

| 优先 | 项目 | 理由 |
|------|------|------|
| ★★★★★ | halo-dev/halo | 38K stars，H2 零依赖，功能最全，任务设计空间最大 |
| ★★★★★ | go-shiori/shiori | 8.7K stars，Go 单二进制，SQLite 内嵌，简洁优雅 |
| ★★★★ | wagtail/wagtail | 18.5K stars，Python 生态标杆，SQLite 模式零配置 |
| ★★★★ | thomiceli/opengist | 2.8K stars，Git 存储免数据库，极简部署 |
| ★★★ | taskcafe/linkding | 5-7K stars，应用类型多样化（看板/书签） |

### 要求B 推荐优先级

| 优先 | 项目 | 理由 |
|------|------|------|
| ★★★★★ | HASANALI117/real-time-forum | Go 全栈，代码完整，论坛+聊天双功能 |
| ★★★★★ | PavloMatveiev/Todo-App | FastAPI+React 经典全栈，架构完整，有 JWT+Nginx |
| ★★★★ | ekaputra07/go-retro | Go 实时看板，功能创新（计时器+表情），1 星 |
| ★★★★ | kajaldeore04/realtime-chat-app | MERN 聊天，UI 精美，Zustand 状态管理，0 星 |

---

## 要求B-2：补充低 Star 项目（10个，star < 20，不重复）

以下 10 个项目与 要求B 首批项目完全无重叠，覆盖了更多应用类型和技术栈。

### 1. rjxby/rss-sum ⭐~0 — Go RSS 聚合+AI 摘要

- 仓库：https://github.com/rjxby/rss-sum
- 技术栈：Go + SQLite + HTMX + Ollama + Docker
- 特点：RSS 订阅聚合器，本地 Ollama LLM 自动生成摘要，HTMX 现代化前端，多阶段 Docker 构建。不依赖外部 AI API，完全本地运行。
- 任务方向：订阅源管理 CRUD、摘要模板定制、前端暗色模式、定时抓取策略、导出 OPML

### 2. HackerLogesh/e-commerce-app-main ⭐0 — 多语言微服务电商

- 仓库：https://github.com/HackerLogesh/e-commerce-app-main
- 技术栈：Node.js + Python Flask + Go + Java Spring Boot (polyglot) + Docker Compose
- 特点：7 个微服务、4 种语言的电商平台，Docker Compose 一键启动。极适合跨语言架构分析的标注任务。
- 任务方向：服务间通信优化、统一 API 网关、日志聚合、健康检查端点、配置中心设计

### 3. pxls00/e-commerce-comprehensive ⭐1 — TypeScript 全栈电商

- 仓库：https://github.com/pxls00/e-commerce-comprehensive
- 技术栈：Nuxt 3 (Vue 3) + Express + PostgreSQL + TypeScript + OpenTelemetry
- 特点：现代化 TS 电商，含前台+管理面板+pgAdmin，OpenTelemetry 可观测性已集成。`./up.sh` 一键启动。
- 任务方向：商品搜索过滤、响应式适配、数据导出、性能监控面板、SEO 元标签

### 4. gadheyan-dev/article_aggregator_app ⭐~0 — Python RSS 聚合器

- 仓库：https://github.com/gadheyan-dev/article_aggregator_app
- 技术栈：Python + React + MongoDB + Redis + Docker + NLP
- 特点：RSS 自动发现与聚合，NLP 关键词提取，全文搜索，前后端分离。适合 RSS 类标注任务。
- 任务方向：OPML 导入导出、AI 分类标签、阅读状态追踪、搜索增强、定时抓取

### 5. rekt-developer/memos ⭐0 — Go 自托管笔记

- 仓库：https://github.com/rekt-developer/memos
- 技术栈：Go + React + SQLite + Docker
- 特点：基于 Memos 的自托管笔记系统，Markdown + SQLite，Docker 单容器。代码结构清晰适合标注。
- 任务方向：Markdown 编辑器增强、标签系统、全文搜索、API 文档完善、移动端适配

### 6. zekrotja/pronote ⭐3 — Rust 笔记灵感管理

- 仓库：https://github.com/zekrotja/pronote
- 技术栈：Rust (后端) + TypeScript/React (前端) + Docker + OIDC
- 特点：Arc 浏览器风格笔记应用，OIDC 认证，Docker Compose 部署。Rust 技术栈的稀有低星全栈项目。
- 任务方向：笔记排序/Folder 功能、标签分类、暗色主题、SSO 集成测试、前端交互优化

### 7. thehijacker/hammond ⭐0 — Go 车辆消费管理

- 仓库：https://github.com/thehijacker/hammond
- 技术栈：Go (Gin/GORM) + VueJS + SQLite + Docker Compose
- 特点：多用户多车辆消费追踪，Go + VueJS 全栈，SQLite 内嵌。应用场景独特，功能完整。
- 任务方向：报表统计图表、数据导出 CSV/PDF、多币种支持、预算提醒、用户权限

### 8. wsargent/recipellm ⭐3 — Python AI 食谱管理

- 仓库：https://github.com/wsargent/recipellm
- 技术栈：Python + Docker + Mealie + Ollama + ntfy
- 特点：AI 驱动食谱管理，Mealie + Ollama 本地 LLM + 通知系统。2025 年创建的新项目，Docker Compose 部署。
- 任务方向：食谱搜索过滤、购物清单生成、营养统计、多用户分享、导入导出格式扩展

### 9. manfredsteger/polly ⭐3 — 投票+日程调度

- 仓库：https://github.com/manfredsteger/polly
- 技术栈：React 18 + Express + PostgreSQL + WebSocket + Docker Compose
- 特点：自托管投票与日程调度，问卷创建、日程投票、WebSocket 实时结果、CSV/PDF 导出、二维码、暗色模式。2025.12 创建。
- 任务方向：匿名投票、截止时间设置、结果可视化图表、多语言支持、权限粒度控制

### 10. prthgajera30/Ecom-Application-main ⭐~0 — Node.js 电商 Monorepo

- 仓库：https://github.com/prthgajera30/Ecom-Application-main
- 技术栈：Node.js + Prisma + MongoDB + Next.js + Python Flask + Docker Compose
- 特点：电商个性化推荐 Monorepo。Node 后端 + Next.js 前台 + 可选 Python Flask 推荐服务。含购物车、订单、商品管理。
- 任务方向：推荐算法调优、A/B 测试框架、性能缓存、管理面板增强、商品搜索优化

---

## 要求B-2 推荐优先级

| 优先 | 项目 | 理由 |
|------|------|------|
| ★★★★★ | HackerLogesh/e-commerce-app-main | 4 种语言的 polyglot 微服务，独特且架构清晰 |
| ★★★★★ | rjxby/rss-sum | Go + HTMX + Ollama，技术栈新颖，本地 AI 免外网 API |
| ★★★★ | zekrotja/pronote | Rust 全栈低星项目稀有，OIDC 认证完整 |
| ★★★★ | manfredsteger/polly | 应用类型独特（投票+调度），WebSocket 实时交互 |
| ★★★ | thehijacker/hammond | Go + VueJS + SQLite，简洁全栈，消费管理场景独特 |

---

## 要求B-3：极简依赖低 Star 项目（10个，star < 20）

筛选标准在 要求B 基础上进一步加强：
- **无 OIDC/OAuth/SSO 等真实第三方认证依赖**
- **无第三方平台依赖**（无 Stripe/支付宝/云服务 API）
- **依赖极少**：SQLite 优先、无 Redis/ES/Kafka、单二进制/单容器
- **完全独立可运行**：clone 后 go build/python app.py 即可启动

### 1. nabbisen/peisear — Rust 看板/问题跟踪 ⭐~0

- 仓库：https://github.com/nabbisen/peisear
- 技术栈：Rust (axum + sqlx + askama) + SQLite + Tailwind/daisyUI
- 依赖：**仅 SQLite**，单二进制 + 单 .db 文件
- 特点：自托管看板，拖拽排序、JWT 认证(非 OIDC)、argon2 密码、看板/列表双视图。"备份就是 cp app.db backup.db"。
- 任务方向：标签系统、搜索过滤、导出功能、暗色主题、看板列自定义

### 2. mstgnz/self-hosted-url-shortener ⭐0 — Go 短链接服务

- 仓库：https://github.com/mstgnz/self-hosted-url-shortener
- 技术栈：Go + SQLite + html/template（零前端框架）
- 依赖：**仅 SQLite**，`go build` 即单二进制
- 特点：Web UI + REST API + CLI 三位一体，QR 码生成、点击统计、自定义短码。纯 Go 标准库渲染 HTML，无 JS 框架。
- 任务方向：管理面板、过期时间设置、统计图表、批量导入、API 鉴权

### 3. caris-events/tunalog — Go 博客平台 ⭐~5

- 仓库：https://github.com/caris-events/tunalog
- 技术栈：Go (Gin) + SQLite (CGO-free) + SimpleMDE + AlpineJS
- 依赖：**仅 SQLite**（纯 Go 实现，免 CGO），单二进制
- 特点：多用户、多语言(中/英)、RSS/sitemap、安装向导、Markdown 编辑器。无外部认证依赖，自建用户系统。
- 任务方向：评论审核、媒体管理、SEO 优化、主题定制、数据迁移

### 4. captain-corp/captain ⭐~3 — Go AI 生成博客引擎

- 仓库：https://github.com/captain-corp/captain
- 技术栈：Go (Fiber) + SQLite + html/template
- 依赖：**仅 SQLite**，单二进制，无 JS 框架
- 特点：实验性博客引擎(主要由 AI 编写)，Markdown + HTML 内容，可定制主题，S3 兼容存储(可选)。v1.9.2 发布于 2024.12。
- 任务方向：主题开发、RSS 生成、SEO 元标签、静态导出、搜索功能

### 5. MyCloudNest/nest-server ⭐2 — Go 文件共享

- 仓库：https://github.com/MyCloudNest/nest-server
- 技术栈：Go (Fiber) + SQLite
- 依赖：**仅 SQLite**，单二进制，2024.12 创建
- 特点：文件上传/下载/临时分享链接，JWT 认证(自建，非 OIDC)，多用户。极简文件共享服务。
- 任务方向：拖拽上传、文件预览、分享过期策略、存储配额、缩略图生成

### 6. aldur/wastebin ⭐0 — Rust 极简 Pastebin

- 仓库：https://github.com/aldur/wastebin
- 技术栈：Rust (axum) + SQLite + zstd 压缩
- 依赖：**仅 SQLite**，单二进制，~0 星 fork
- 特点：代码片段分享，语法高亮、加密粘贴(Argon2+ChaCha20Poly1305)、QR 码、阅后即焚、暗/亮模式、拖拽上传。
- 任务方向：粘贴集合管理、密码保护增强、API 接口、Markdown 预览、定时清理

### 7. perber/leafwiki ⭐~5 — Go Markdown Wiki

- 仓库：https://github.com/perber/leafwiki
- 技术栈：Go + SQLite (FTS5 全文搜索)
- 依赖：**仅 SQLite**，单二进制
- 特点：Markdown Wiki，树形页面结构、文件/图片上传、全文搜索。2025 年活跃开发。自建用户系统，无第三方认证。
- 任务方向：页面版本历史、导出静态 HTML、协作编辑、面包屑导航、侧边栏目录

### 8. AndreHeber/go-sqlite-blog ⭐~10 — Go 全功能博客

- 仓库：https://github.com/AndreHeber/go-sqlite-blog
- 技术栈：Go 1.22+ + SQLite + html/template
- 依赖：**仅 SQLite**，单二进制 + 一个 .db 文件
- 特点：用户角色(admin/editor/author)、Markdown 文章、评论审核、分类标签(多对多)、媒体上传、静态页面、全文搜索、分页。功能覆盖完整博客所需。
- 任务方向：草稿功能、定时发布、邮件订阅、XML-RPC 接口、文章导入导出

### 9. Iteranya/anita-web-studio ⭐11 — Python 单文件 CMS

- 仓库：https://github.com/Iteranya/anita-web-studio
- 技术栈：Python (FastAPI) + AlpineJS + SQLAlchemy + SQLite
- 依赖：**仅 SQLite**（单 .db 文件），pip install 后即运行
- 特点："One-File Wonder" CMS。整个站点存在一个 SQLite 文件中。AlpineJS 轻量前端，无 React/Vue 重框架。自建认证系统。
- 任务方向：页面构建器、媒体库管理、模板系统、API 扩展、多语言支持

### 10. abhi-g80/chipku ⭐0 — Go 零依赖 Pastebin

- 仓库：https://github.com/abhi-g80/chipku
- 技术栈：Go + **内存存储**（无数据库）
- 依赖：**零依赖**，单二进制，无数据库、无文件系统依赖
- 特点："No-frill pastebin"。内存级存储，重启即清空。纯 Go 标准库实现，监听 :8080 即可用。适合最小化任务设计。
- 任务方向：语法高亮、持久化存储、API 接口、过期时间、前端美化

---

## 要求B-3 推荐优先级

| 优先 | 项目 | 理由 |
|------|------|------|
| ★★★★★ | **caris-events/tunalog** | Go 博客平台，多用户+多语言+RSS，SQLite 单二进制，功能完整度最高 |
| ★★★★★ | **AndreHeber/go-sqlite-blog** | 全功能博客，10 张数据表，用户角色+评论+分类标签，任务空间极大 |
| ★★★★ | **nabbisen/peisear** | Rust 看板，拖拽+JWT+SQLite，技术栈独特，单文件备份理念优雅 |
| ★★★★ | **aldur/wastebin** | Rust 粘贴板，加密+压缩+QR+语法高亮，功能细粒度适合多类型任务 |
| ★★★ | **mstgnz/self-hosted-url-shortener** | Go URL 短链接，Web+API+CLI 三位一体，0 星 0 框架，纯标准库 |

---

## 全部项目统计总览

| 要求 | 数量 | 技术栈覆盖 | 应用类型覆盖 |
|------|------|-----------|-------------|
| 要求A (高星) | 10 | Java, Go, Python, C#, TypeScript | 博客/CMS/论坛/聊天/看板/书签/代码片段/Wiki |
| 要求B-1 (低星) | 10 | Go, Python, JavaScript, MERN, Rust | 论坛/聊天/看板/Todo/博客/代码片段/CLI |
| 要求B-2 (低星) | 10 | Go, Python, Rust, TypeScript, 多语言混合 | RSS/电商/笔记/消费/食谱/投票 |
| 要求B-3 (极简低星) | 10 | Go, Rust, Python | 看板/短链接/博客/Wiki/文件共享/Pastebin/CMS |
| **合计** | **40** | **8 种语言** | **20+ 种应用类型** |

---

## 要求B-4：第四批低 Star 项目（10个，star < 20）

筛选标准同 要求B：star < 20、无 OIDC/第三方平台、依赖少（SQLite 优先）、独立可运行、与前 30 个不重复。

### 1. ronithdhanesh/HeroHabit ⭐0 — Python 习惯追踪

- 仓库：https://github.com/ronithdhanesh/HeroHabit
- 技术栈：Python (FastAPI) + React + SQLite + SQLAlchemy
- 依赖：**仅 SQLite**
- 特点：全栈习惯追踪 Web 应用，打卡连击(Streaks)、日历视图、签到系统、前后端分离。无第三方认证，自建用户系统。
- 任务方向：周/月统计视图、习惯分类标签、提醒通知、数据导出、目标设定

### 2. azybler/mon ⭐0 — Go 个人仪表盘

- 仓库：https://github.com/azybler/mon
- 技术栈：Go + React + BadgerDB（嵌入式 KV 存储）
- 依赖：**仅 BadgerDB**（嵌入式中无需外部服务）
- 特点：一站式个人管理仪表盘，整合书签、笔记、Todo、电影、YouTube。布尔标签过滤、暗/亮主题、拖拽布局。无外部认证。
- 任务方向：看板视图、搜索功能、RSS 订阅集成、数据备份恢复、自定义 Widget

### 3. bookstairs/bookstairs ⭐~5 — Go 电子书图书馆

- 仓库：https://github.com/bookstairs/bookstairs
- 技术栈：Go + SQLite + bluge（嵌入式搜索引擎）
- 依赖：**仅 SQLite + bluge**（均嵌入式），单二进制分发
- 特点：自托管电子书图书馆，支持多用户、自动元数据抓取、全文搜索、单文件分发。首次运行自动建库。
- 任务方向：OPDS 协议支持、阅读进度追踪、分类标签、封面管理、导入导出

### 4. tardisx/linkwallet ⭐~0 — Go 书签管理器（全文搜索）

- 仓库：https://github.com/tardisx/linkwallet
- 技术栈：Go + Bleve（嵌入式搜索引擎）+ 单二进制
- 依赖：**仅 Bleve**（嵌入式），单二进制
- 特点：自托管书签管理器，自动抓取页面全文内容建立索引，自动重新抓取更新，Bookmarklet 快捷添加。无需外部搜索引擎。
- 任务方向：标签自动建议、浏览器扩展、暗色模式、OPML 导入、RSS 检测

### 5. rikhuijzer/fx ⭐~5 — Go 自托管微型博客

- 仓库：https://github.com/rikhuijzer/fx
- 技术栈：Go + SQLite + Markdown
- 依赖：**仅 SQLite**，单二进制
- 特点：极简微型博客(Microblog)，公开笔记本模式，内置全文搜索、RSS/Blogroll、POSSE 多平台同步、Shell 脚本备份。极简 Web 写作界面。
- 任务方向：Markdown 编辑器增强、图片上传、分类标签、API 接口、静态 HTML 导出

### 6. ascender1729/CodeSage ⭐1 — Python 代码审查助手

- 仓库：https://github.com/ascender1729/codesage
- 技术栈：Python (Flask) + Web UI + CLI
- 依赖：**无数据库**（文件系统），pip install 即用
- 特点：代码审查工具，函数长度、命名规范、import 风格、McCabe 复杂度、docstring 检查、测试覆盖率分析、并行处理、Git 集成 PR 分析。Web + CLI 双界面。
- 任务方向：审查规则自定义、HTML 报告生成、GitHub PR 集成、评分可视化、增量审查

### 7. tibecvp/BudgetTracker ⭐0 — Python 网页记账

- 仓库：https://github.com/tibecvp/BudgetTracker
- 技术栈：Python (Flask) + SQLite + Bootstrap + Chart.js
- 依赖：**仅 SQLite**，`python app.py` 即运行
- 特点：Web 端收支追踪器，用户认证(自建)、收支分类、饼图/折线图可视化、交易增删改查、余额汇总。经典 Flask 全栈结构。
- 任务方向：预算额度设置、月度报表、CSV 导入导出、多币种支持、移动端适配

### 8. Cyclenerd/bookmarks-manager ⭐~5 — Python 书签管理器

- 仓库：https://github.com/Cyclenerd/bookmarks-manager
- 技术栈：Python + SQLite + Docker
- 依赖：**仅 SQLite**，HTTP Basic Auth（非 OIDC）
- 特点：层级文件夹书签管理，自动抓取 favicon 缓存，Firefox 书签导入/导出，Docker 单容器部署。简洁实用。
- 任务方向：Chrome 书签导入、全文搜索、标签系统、公开分享页、暗色主题

### 9. Tanq16/ExpenseOwl ⭐~8 — Go 消费追踪器

- 仓库：https://github.com/Tanq16/ExpenseOwl
- 技术栈：Go + SQLite + 精美 Web UI
- 依赖：**仅 SQLite**，单二进制或 Docker 部署
- 特点：极简自托管消费追踪器，漂亮的现代化 UI，支出分类统计，CSV 导入。无需注册即可使用（可选自建认证）。
- 任务方向：预算管理、图表统计、周期性消费提醒、多账户支持、数据导出

### 10. nar1nari/ritual ⭐0 — Rust 极简习惯追踪

- 仓库：https://github.com/nar1nari/ritual
- 技术栈：Rust + 本地文件存储
- 依赖：**零依赖**（纯文件），`cargo install` 即 CLI 工具
- 特点：极简 CLI 习惯追踪器，add/save/list 命令，可嵌入 Shell 启动配置。2025.08 创建，代码量极小但完整。
- 任务方向：Web UI 界面、统计可视化、Git 风格打卡热力图、SQLite 迁移、提醒通知

---

## 要求B-4 推荐优先级

| 优先 | 项目 | 理由 |
|------|------|------|
| ★★★★★ | **ronithdhanesh/HeroHabit** | FastAPI+React+SQLite 全栈，0 星，习惯追踪类型独特，任务空间大 |
| ★★★★★ | **azybler/mon** | 个人仪表盘整合多种功能，Go+React+嵌入式DB，0 星，架构新颖 |
| ★★★★ | **rikhuijzer/fx** | 微型博客，Go+SQLite+Markdown，RSS 生态完整，5 星 |
| ★★★★ | **ascender1729/CodeSage** | 代码审查工具，Python Flask，1 星，应用类型独特 |
| ★★★ | **tibecvp/BudgetTracker** | Flask+SQLite+Bootstrap 经典全栈，0 星，结构正统适合标注 |

---

## 全部项目统计总览（更新）

| 要求 | 数量 | 技术栈覆盖 | 应用类型覆盖 |
|------|------|-----------|-------------|
| 要求A (高星) | 10 | Java, Go, Python, C#, TypeScript | 博客/CMS/论坛/聊天/看板/书签/代码片段/Wiki |
| 要求B-1 (低星) | 10 | Go, Python, JavaScript, MERN, Rust | 论坛/聊天/看板/Todo/博客/代码片段/CLI |
| 要求B-2 (低星) | 10 | Go, Python, Rust, TypeScript, 多语言 | RSS/电商/笔记/消费/食谱/投票 |
| 要求B-3 (极简低星) | 10 | Go, Rust, Python | 看板/短链接/博客/Wiki/文件共享/Pastebin/CMS |
| 要求B-4 (低星) | 10 | Go, Rust, Python | 习惯追踪/仪表盘/电子书/书签/微型博客/代码审查/记账 |
| **合计** | **50** | **8 种语言** | **25+ 种应用类型** |

---

## 要求C：C++ Qt 低 Star 项目（10个，star < 20）

筛选标准：C++ Qt5/Qt6、star < 20、无 OIDC/第三方平台、自包含桌面应用（非框架/库）、独立可运行。

### 1. AngryFender/Remini ⭐13 — Qt6 实时 Markdown 编辑器

- 仓库：https://github.com/AngryFender/Remini
- 技术栈：C++ (93.8%) + Qt6 Widgets + CMake
- 特点：轻量级实时 Markdown 渲染编辑器，自定义 Lexer 语法高亮、撤销/重做、搜索、多主题、表格/图片支持。从零手写解析器，代码结构清晰。
- 任务方向：导出 HTML/PDF、自定义主题系统、图片拖拽插入、代码块增强、自动保存

### 2. Lee123-Git/Notepad ⭐~5 — Qt6.9 现代记事本

- 仓库：https://github.com/Lee123-Git/Notepad
- 技术栈：C++17 + Qt 6.9.1 + CMake + vcpkg + spdlog
- 特点：模块化架构（FileManager/EditManager/FontManager/ShortcutManager），查找替换、字体管理、快捷键系统、日志系统。架构清晰适合标注分析。
- 任务方向：标签页支持、会话恢复、行号显示、编码检测、插件接口

### 3. dheerajshenoy/navi ⭐4 — Qt6 键盘驱动文件管理器

- 仓库：https://github.com/dheerajshenoy/navi
- 技术栈：C++ + Qt6 + Lua 脚本 + CMake
- 特点：Linux 键盘驱动文件管理器，异步文件操作、Lua 配置/脚本、图片/PDF 预览。2024.10 创建，GPLv3。
- 任务方向：面包屑导航、文件搜索过滤、批量重命名、FTP 支持、暗色主题

### 4. Bamzzo/QTPaint ⭐0 — Qt6 绘图软件

- 仓库：https://github.com/Bamzzo/QTPaint
- 技术栈：C++17 + Qt 6.9.0 + QPainter
- 特点：纯代码绘图软件（无 Designer），自由画笔、直线/矩形/椭圆/箭头/星形/菱形/心形、橡皮擦、50 步撤销/重做、导出 PNG/JPEG/BMP。
- 任务方向：图层管理、填充工具、文本工具、选区操作、画布缩放

### 5. EllarBooher/CalQ ⭐0 — Qt6 科学计算器

- 仓库：https://github.com/EllarBooher/CalQ
- 技术栈：C++23 + Qt6 Widgets + CMake + vcpkg
- 特点：科学计算器，文本输入解析数学表达式，支持 sin/pow/log 等函数。CMake+vcpkg 现代构建体系。
- 任务方向：历史记录、变量存储、图形绘制模式、单位换算、表达式语法树可视化

### 6. waheedsarem/musicplayer ⭐0 — Qt6 音乐播放器

- 仓库：https://github.com/waheedsarem/musicplayer
- 技术栈：C++ + Qt6 + QMediaPlayer
- 特点：简洁音乐播放器，播放/暂停、随机/循环、音量控制、时间线、播放列表管理。2025.01 创建。
- 任务方向：歌词显示、均衡器、封面展示、播放列表导入导出、快捷键

### 7. celestialcrafter/fenlu ⭐3 — Qt6 图片管理器

- 仓库：https://github.com/celestialcrafter/fenlu
- 技术栈：C++ + Qt6 + CMake
- 特点：受 qimgv 启发的可扩展媒体管理器，跨平台(Linux/Windows)。2024.08 创建，2025.03 更新。已标记为"基本完成"。
- 任务方向：标签管理、批量操作、幻灯片模式、格式转换、快捷键自定义

### 8. bestxiangest/Qt-Calendar ⭐8 — Qt 日历程序

- 仓库：https://github.com/bestxiangest/Qt-Calendar
- 技术栈：C++ + Qt Widgets + JSON 存储
- 特点：完整日历应用，日程增删改查(JSON 本地存储)、天气预报、日程提醒、日/月视图切换。
- 任务方向：重复日程、农历显示、日程导出、桌面通知、暗色主题

### 9. caiwuu/openCap ⭐~5 — Qt6 轻量截图工具

- 仓库：https://github.com/caiwuu/openCap
- 技术栈：C++17 + Qt6 + CMake
- 特点：QQ 截图风格，区域/窗口/全屏截图、系统托盘、剪贴板集成，仅 ~400KB 二进制。跨平台。
- 任务方向：标注工具(箭头/文字/马赛克)、贴图功能、滚动截图、GIF 录制

### 10. arcticlampyrid/twentyfourpoint ⭐0 — Qt6 24点数学游戏

- 仓库：https://github.com/arcticlampyrid/twentyfourpoint
- 技术栈：C++ + Qt6 + CMake
- 特点：经典 24 点数学卡牌游戏，GUI 交互界面，AGPLv3。2024.03 创建，课程项目转化开源。
- 任务方向：难度分级、计时挑战、排行榜、提示系统、多语言

---

## 要求C 推荐优先级

| 优先 | 项目 | 理由 |
|------|------|------|
| ★★★★★ | **AngryFender/Remini** | Qt6 自定义 Lexer 实时 Markdown 编辑器，代码架构优秀，13 星 |
| ★★★★★ | **dheerajshenoy/navi** | 键盘驱动+异步+Lua脚本，4 星，架构现代，任务设计空间大 |
| ★★★★ | **Bamzzo/QTPaint** | 0 星绘图软件，多种图形+撤销系统，功能完整适合多类型任务 |
| ★★★★ | **EllarBooher/CalQ** | 0 星 Qt6 科学计算器，C++23+vcpkg 现代技术栈 |
| ★★★ | **Lee123-Git/Notepad** | Qt6.9 模块化记事本，spdlog+vcpkg，架构清晰 |
