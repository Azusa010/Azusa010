# Azusa010 👋

[English Version](README.md)

🎓 **在校学生**  
🔭 专注 **AI Agent** 系统与开发者工具开发  
📝 博客：[saki-blog.vercel.app](https://saki-blog.vercel.app/)

---

### 🌟 核心项目

#### 🤖 [saki-bot](https://github.com/Azusa010/saki-bot) — 本地优先个人 AI Agent

> *桌面端的本地 Agent 运行时系统*  
> 基于 Electron、TypeScript 与 Python 构建，通过严格的分层契约与纵深防御体系，让本地 Agent 在受控沙箱内安全调用系统能力。

- **📐 Agent 能力**
  - **上下文工程**：提示词编排、状态栏（环境信息注入）与上下文压缩。
  - **用户记忆与知识库**：记忆层次划分（工作记忆、长期记忆）、存储格式（Simple Notes / Advanced JSON Cards）、长期记忆分类（情景记忆 / 语义记忆 / 程序记忆），以及知识库向量存储与多路召回。
  - **工具体系**：网络搜索、代码解释器、持久化命令行、目录浏览、`grep`/`glob`、`old string -> new string` 文件编辑（编辑后自动运行 Linter 语法检查），支持无副作用工具并行调用。
  - **代码能力**：将精确计算与严格逻辑推导交由代码工具执行；用代码引导 Agent 准确填写工具参数；基于 A2UI 类协议实现生成式 UI，并探索让 Agent 参考高质量范例编写新 Agent。
- **🛡️ 五层安全策略链**
  - 工具调用逐层穿透：`Scope`（任务授权）➔ `Retriever`（能力检索）➔ `Binder`（参数校验与路径解析）➔ `Executor`（策略评估）➔ `Path-Guard`（规范化与符号链接逃逸阻断），杜绝越权破坏本地文件系统。
- **📊 真实场景评估**
  - 内置端到端评测框架，涵盖 **真实日常办公、GAIA 复杂多步推理、τ-bench 人机交互协作** 等 38 组核心评测集，并在真实硬件环境运行验证。
- **🏗️ 工程化**
  - 采用 Monorepo 架构，全流程执行 `pnpm verify`，整合 TypeScript 类型检查、ESLint、Python Ruff、Vitest 与 Pytest 交叉质量门禁。

#### 🦀 [GeminiLink](https://github.com/Azusa010/GeminiLink) — 面向 Gemini Task Mode 的 Rust 本地桥接器

> *基于 Rust + Tokio + Axum 构建的高性能本地文件与受控命令桥接器，专为与 Antigravity 双持开发设计。*

- **⚡ 单二进制与零服务器穿透**：内置本地控制台（`/_ui`），支持 Cloudflare Quick/Named Tunnel 与 SSH 隧道。
- **🔒 防冲突双持机制**：支持 SHA-256 乐观锁（`/write` 与 `/patch` 返回 `409 Conflict` 检测）、原子写入落盘及 Git Worktree 隔离脚本。
- **🛡️ 纵深安全防护**：常量时间 Bearer Token 校验、目录与事件总线权限隔离、规范化路径守卫（`path_guard.rs`）、白名单命令执行与全链路 JSONL 审计日志。

---

### 🤝 开源贡献

- **[langgenius/dify](https://github.com/langgenius/dify/pull/44158)** — 重构 Tencent Trace 单元测试，移除冗余类型转换（`Merged`）
- **[Arize-ai/phoenix](https://github.com/Arize-ai/phoenix/pull/17001)** — 重构 `evals` 模块（`wrapper.py` ➔ `llm.py`）并提供向后兼容层（`Merged`）
- **[Abel-ai-lab/Andrey](https://github.com/Abel-ai-lab/Andrey/pull/1271)** & **[#1264](https://github.com/Abel-ai-lab/Andrey/pull/1264)** — 补充测量文档示例与指标异常场景的单元测试（`Merged`）

---

### 💻 更多应用实践

- **🎨 [SakiFlow](https://github.com/Azusa010/SakiFlow)**：基于 Vue 3 + TypeScript + Pinia + Monaco Editor 构建的 AI 工作流平台前端。
- **📺 [SakiVault](https://github.com/Azusa010/SakiVault)**：基于 Vue 3 + TypeScript + Electron 构建的动漫桌面媒体中心，对接 Bangumi 开放 API。
- **📝 [SakiBlog](https://github.com/Azusa010/SakiBlog)**：基于 Vue 构建的个人技术博客（[在线访问](https://saki-blog.vercel.app/)）。

---

### 🛠️ 技术栈

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)![CSS](https://img.shields.io/badge/CSS-563d7c?&style=flat&logo=css3&logoColor=white)

![Top Langs](https://github-readme-stats.vercel.app/api/top-langs/?username=Azusa010&layout=compact)
