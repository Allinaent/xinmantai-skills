# C++ Qt 低Star项目搜索

## 目标

从GitHub搜索star极少(<20)、C++ Qt5/Qt6实现的桌面应用项目，用于代码标注任务。

## 筛选标准（必须全部满足）

1. **Stars < 20**：未被发现或极少关注（越低越好，0-5星优先）
2. **C++ + Qt5/Qt6**：使用Qt框架（Widgets或QML）
3. **2024-2026年创建或活跃**：项目较新
4. **自包含桌面应用**：非库、非框架、非插件、非QML组件
5. **无第三方认证依赖**：无OAuth/OIDC/云账号
6. **可独立编译运行**：clone后CMake+qmake即可编译，不依赖特定CI/CD
7. **代码量足够支撑5条以上任务**：有一定的界面和功能

## 与Web项目的区别

C++ Qt项目的特点是：
- **桌面应用**而非Web应用，用户通过GUI交互
- 用**CMake/qmake**构建，非docker-compose
- 数据存储用**本地文件/SQLite/JSON**，非远程数据库
- 适合的标注任务包括：UI改进、功能迭代、跨平台适配、Bug修复、性能优化

## 搜索策略

### GitHub搜索

```
stars:1..15 language:c++ topic:qt6 pushed:>2024-01-01
stars:1..15 language:c++ qt5 OR qt6 application pushed:>2024-01-01
stars:1..15 language:c++ topic:qt5 pushed:>2024-01-01
stars:1..15 language:c++ "Qt6" OR "Qt 6" application pushed:>2024-01-01
```

### Web搜索词模板

```
github.com C++ Qt5 Qt6 open source application 2024 2025 text editor note todo markdown self-contained "0 stars" OR "1 star"
github.com C++ Qt6 application project 2024 2025 text editor markdown note todo calendar file manager low stars
github.com C++ Qt6 open source desktop application image viewer calculator timer 2024 2025 stars:<15
github.com C++ Qt6 image viewer screenshot tool music player paint drawing 2024 2025 low stars
```

### 按应用类型搜索关键词

| 类型 | 搜索关键词 |
|------|-----------|
| 文本/代码编辑器 | notepad, text editor, code editor, markdown editor |
| 笔记 | note, notes app, diary, journal |
| 待办/任务 | todo, task, kanban |
| 文件管理 | file manager, file browser |
| 绘图 | paint, drawing, whiteboard, sketch |
| 计算器 | calculator, scientific calculator |
| 音乐/媒体 | music player, audio player, media player |
| 图片 | image viewer, photo viewer, gallery |
| 日历 | calendar, planner, schedule |
| 截图 | screenshot, screen capture, snip |
| 游戏 | game, card game, puzzle |
| 计时器 | timer, pomodoro, stopwatch, countdown |
| 密码管理 | password manager |

## 验证检查清单

- [ ] Stars < 20
- [ ] 语言为C++（代码占比>50%）
- [ ] 使用Qt5或Qt6
- [ ] 是应用程序（非库、非插件）
- [ ] 2024-2026有提交
- [ ] 有CMakeLists.txt或.pro文件
- [ ] 不需要第三方账号/API
- [ ] clone后能编译（依赖仅为Qt+标准库的优先）
- [ ] 代码结构清晰，有3+源文件
- [ ] 不是fork的空壳
