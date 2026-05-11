# 低Star开源项目搜索（极简依赖）

## 目标

从GitHub搜索star极少(<20)、依赖极简、自包含完整应用的开源项目，用于代码标注任务。

## 筛选标准（必须全部满足）

1. **Stars < 20**：未被发现或极少关注的项目（越低越好，0-5星优先）
2. **2024-2026年创建或活跃**：项目较新
3. **无OIDC/OAuth/SSO等真实第三方认证依赖**：自建简单认证(JWT/Session)或无认证
4. **无第三方平台依赖**：无Stripe/支付宝/云服务API/外部SaaS
5. **依赖极少**：SQLite优先，无Redis/ElasticSearch/Kafka/MySQL，单二进制或单容器
6. **完全独立可运行**：clone后 `go build`/`python app.py`/`cargo build` 即可启动
7. **是完整应用**：非框架、非模板、非脚手架、非教程demo
8. **代码量足够支撑5条以上任务**：有一定的模块和功能

## 搜索策略

### GitHub高级搜索（推荐）

由于web搜索很难找到0星项目，优先使用GitHub内置搜索：
```
stars:1..20 pushed:>2024-01-01 language:go self-hosted blog OR forum OR chat
stars:1..15 pushed:>2024-01-01 language:rust "single binary" sqlite
stars:1..15 pushed:>2024-06-01 language:python "self-contained" task manager
stars:1..20 pushed:>2024-01-01 topic:blog-engine
stars:1..15 pushed:>2024-06-01 topic:self-hosted topic:forum
stars:1..15 pushed:>2024-06-01 topic:chat-application sqlite
stars:1..15 pushed:>2024-01-01 topic:kanban OR topic:task-management
```

### Web搜索词模板

```
github.com 2024 2025 "sqlite" self-contained single binary web app {类型} "0 stars" OR "1 star" docker simple
github.com low stars 2024 2025 open source {应用类型} go python rust sqlite embedded
```

## 常见搜索陷阱

- 避免搜到已有几百star的知名项目（`stars:1..20`要精确）
- 避免搜到框架/库（过滤词：NOT framework NOT template NOT boilerplate）
- 避免OIDC项目（过滤词：NOT OIDC NOT OAuth，或手动检查）
- 避免依赖重的项目（优先SQLite，排除 "redis" "kafka" "elasticsearch"）

## 应用类型轮换

为避免重复，每次搜索尽量覆盖不同类型：论坛/社区、即时通讯/聊天、看板/Kanban、待办/Todo、博客/CMS、代码片段/Pastebin、CLI工具、RSS阅读器、电商、笔记、消费追踪、食谱、投票/问卷、个人仪表盘、电子书库、书签、Markdown编辑器、Wiki、微博客、代码审查、文件共享、短链接、习惯追踪、图片管理

## 验证检查清单

- [ ] Stars < 20
- [ ] 2024-2026年有提交
- [ ] clone后能独立运行
- [ ] 无OIDC/OAuth/SSO
- [ ] 无Stripe/PayPal/云存储等外部API依赖
- [ ] SQLite或内嵌DB优先
- [ ] 非fork的空壳仓库
- [ ] 代码量至少几百行
