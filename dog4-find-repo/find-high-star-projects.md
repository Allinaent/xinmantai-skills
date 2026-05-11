# 高Star开源项目搜索

## 目标

从GitHub搜索适合做代码标注任务的高质量开源项目。

## 筛选标准（必须全部满足）

1. **Stars > 500**：有足够社区认可的项目
2. **2024-2026年活跃**：最近有提交或发版
3. **自包含，不依赖外网接口**：无GitHub Actions/第三方API/云服务强依赖
4. **可在Docker中本地复现**：有Dockerfile或docker-compose，可一键构建运行
5. **是完整应用，非框架/模板/脚手架**：是真正可用的软件产品
6. **功能丰富可支撑5-20条多样化任务**：代码量适中，模块多
7. **难度适中**：不是demo级别也不是百万行企业项目

## 搜索策略

### 搜索词模板

按技术栈分批搜索：
```
github.com {语言} open source {应用类型} application 2024 2025 stars:>500 docker self-contained
```

常用应用类型：blog, forum, chat, kanban, task manager, pastebin, bookmark, wiki, cms, ecommerce, note, rss, file sharing

### 多轮搜索流程

1. **第一轮**：按语言搜索（Java、Go、Python、Rust、C#、TypeScript各搜一轮）
2. **第二轮**：按应用类型搜索（博客、论坛、聊天、看板等）
3. **第三轮**：针对候选项目搜索详情验证（stars、技术栈、Docker支持、最近活动）

### 搜索示例

```
github open source node.js express next.js full stack blog task manager application 2024 2025 stars:>500 docker
github rust open source web application full stack axum actix 2024 2025 stars:>500 docker self-contained
github python flask django open source full stack blog forum application 2024 2025 stars:>1000 self-contained
github go golang open source web application forum wiki pastebin 2024 2025 stars:>500 docker self-contained
github open source full stack application C# .NET asp.net core blog forum 2024 2025 stars:>500 docker
```

## 技术栈覆盖

每次搜索尽量覆盖多种语言：Java (Spring Boot)、Go (Gin/Fiber/Echo)、Python (Django/Flask/FastAPI)、Rust (Axum/Actix)、C# (.NET/Blazor)、TypeScript/Node.js (Next.js/NestJS/Express)

## 应用类型覆盖

博客/CMS、论坛/社区、即时通讯/聊天、看板/项目管理、书签管理、代码片段/Pastebin、Wiki/知识库、电商、RSS阅读器、文件共享、笔记

## 验证检查清单

- [ ] Stars > 500
- [ ] 最近6个月有提交或release
- [ ] 有Dockerfile或docker-compose.yml
- [ ] 不依赖GitHub Actions等CI才能运行
- [ ] 不强制依赖外部API（可mock或skip的可以）
- [ ] 数据库可用SQLite/H2替代MySQL的优先
- [ ] 不是纯模板/脚手架/教程项目
- [ ] 代码结构清晰，至少5个以上模块
