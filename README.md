# AI 人机协作 · 软件开发术语手册

一份单文件、可离线打开的中文术语速查手册：收录 **338 个**与软件开发、AI 辅助编程和人机协作相关的常见名词，分 **15 个主题**，每个术语包含中文名、英文名、简明解释，以及它为什么有助于 AI 人机协作；扩展领域的术语还附有典型使用场景，UI 与交互设计一批另附常见误区与相关术语（可点击跳转）。

在线访问：https://gasdyueer.github.io/ai-dev-glossary/
源码仓库：https://github.com/gasdyueer/ai-dev-glossary

## 内容结构

| # | 主题 | 术语数 |
|---|------|--------|
| 01 | 开发流程 Development Workflow | 17 |
| 02 | 代码质量 Code Quality | 20 |
| 03 | 架构设计 Architecture | 20 |
| 04 | 测试与调试 Testing & Debugging | 24 |
| 05 | 版本控制 Version Control | 24 |
| 06 | 需求与协作 Requirements & Collaboration | 20 |
| 07 | AI / LLM 相关概念 AI & LLM Concepts | 30 |
| 08 | 前端开发 Frontend Development | 35 |
| 09 | 游戏开发 Game Development | 35 |
| 10 | 移动端开发 Mobile Development | 12 |
| 11 | 后端与数据库 Backend & Databases | 22 |
| 12 | DevOps 与运维 DevOps & SRE | 16 |
| 13 | 嵌入式与系统底层 Embedded & Systems | 16 |
| 14 | 数据与机器学习工程 ML & Data Engineering | 16 |
| 15 | UI 与交互设计 UI & Interaction Design | 31 |

> 08–14 是 2026-12-22 的扩展批次，共 152 条，每条新增「典型场景」字段。
> 15 是 2026-12-25 的增补批次，共 31 条：9 条指定原则（自解释、渐进式披露、空间连续性、键盘优先与指令化、乐观更新、撤销优于确认、边缘状态的同等打磨、上下文感知、意图驱动）+ 22 条 UI 基础概念，每条新增「常见误区」「相关术语」两个字段。

## 页面功能

- 即时搜索：按中文名、英文名、解释、典型场景、常见误区、相关术语过滤，命中词高亮；按 `/` 聚焦搜索框，按 `Esc` 清空
- 主题筛选：顶部标签按 15 个主题过滤，显示「当前显示 / 总数」，标签自动换行成多行（手机上为单行横向滑动）
- 目录：页面顶部按 15 个主题生成跳转卡片
- 英文名称索引：页面底部可折叠的 A–Z 索引，点任意条目跳到对应术语卡片
- 相关术语：术语卡片里的「相关术语」可直接点击跳到对应卡片并高亮；若当前有搜索词或主题筛选，会先清空再跳转
- 随机一词：随机跳到一条术语并高亮闪烁
- 自动适配浅色 / 深色模式，支持打印，移动端单列布局

## 本地打开

直接双击 `index.html`，或用任意静态服务器打开即可，无需构建、无外部依赖。

## 来源

页面底部「来源与参考」列出了主要参考链接，包括：

- Martin Fowler · Exploring Generative AI 系列（Thoughtworks，Birgitta Böckeler 等）
- Anthropic · Best practices for Claude Code
- GitHub · spec-kit、awesome-copilot
- AGENTS.md、humanlayer/12-factor-agents、Model Context Protocol
- Thoughtworks Technology Radar · AI-friendly code design
- GitHub Blog · Spec-driven development with AI
- Cline Docs · Memory Bank、Wikipedia · Vibe coding
- MDN Web Docs · Glossary of web terms、web.dev · Core Web Vitals
- Game Programming Patterns、Unity Manual · Glossary、ellisonleao/magictools
- Kubernetes Documentation · Glossary、Google SRE Book · Glossary
- Google Machine Learning Glossary、cppreference · Undefined behavior、Android Developers
- Nielsen Norman Group · 10 Usability Heuristics、Progressive Disclosure、Recognition and Recall、Spatial Memory、Contextual Menus、Accelerators、User Control and Freedom、Confirmation Dialogs、Empty States、Error-Message Guidelines、Skeleton Screens 等
- W3C WAI-ARIA APG · Developing a Keyboard Interface；WCAG 2.2 · Target Size / Contrast / Focus Visible
- Apple Human Interface Guidelines · Undo and Redo、Keyboards
- Apollo GraphQL Docs · Optimistic mutation results；React Docs · useOptimistic
- VS Code Docs · User Interface（Command Palette）；Don Norman · Affordances and Design

术语解释为结合上述公开资料与通用软件工程知识的归纳整理，英文名以原文为准。

## License

页面内容与版式可自由查阅与引用；引用的外部文章与链接版权归原作者所有。
