# Azusa010 👋

[English Version](README.md)

🎓 **在校学生**  
🔭 专注 **AI Agent** 系统与开发者工具开发  
💡 做本地优先的 Agent 运行时：记忆、工具链、安全沙箱与真实场景评测  
📝 博客：[saki-blog.vercel.app](https://saki-blog.vercel.app/)  
📫 联系：[m3171470760@gmail.com](mailto:m3171470760@gmail.com)  
✨ 开放 AI Agent / 开发者工具方向的实习与合作机会

---

### 🌱 近期动态

- 🛠️ **在做**：`saki-bot`（本地 Agent 运行时）与 `GeminiLink`（Gemini Task Mode 的 Rust 桥接器）
- 📚 **在学**：Agent 评测、RAG 与长期记忆
- 🤝 **寻求**：AI Agent / 开发者工具方向的实习与合作机会

---

### 🌟 核心项目

#### 🤖 [saki-bot](https://github.com/Azusa010/saki-bot) — 本地优先个人 AI Agent

> *桌面端的本地 Agent 运行时系统*  
> 基于 Electron、TypeScript 与 Python 构建，通过严格的分层契约与纵深防御体系，让本地 Agent 在受控沙箱内安全调用系统能力。

🔗 [源码](https://github.com/Azusa010/saki-bot) · [Demo 文档](https://github.com/Azusa010/saki-bot/blob/master/docs/DEMO.md) · [架构图](https://github.com/Azusa010/saki-bot/blob/master/docs/architecture.html)

- **📐 Agent 能力**：提示词编排、状态栏环境注入与上下文压缩；工作记忆 / 长期记忆分层，Simple Notes / Advanced JSON Cards 存储格式与情景 / 语义 / 程序记忆分类；知识库向量存储与多路召回。
- **🛠️ 工具体系**：网络搜索、代码解释器、持久化命令行、目录浏览、`grep`/`glob`、`old string -> new string` 文件编辑（编辑后自动运行 Linter 检查）；支持无副作用工具并行调用。
- **🛡️ 八层安全流水线**：`Scope`（任务授权）➔ `Retriever`（能力检索）➔ `Context`（有效任务上下文）➔ `Alignment`（步骤顺序校验）➔ `Binder + Path-Guard`（参数校验与路径防御）➔ `Sidecar`（提示词注入筛查）➔ `Permission`（用户审批与反 TOCTOU 校验）➔ `Idempotency`（幂等重试）。
- **📊 真实场景评估**：内置端到端评测框架，涵盖真实日常办公、GAIA 复杂多步推理、τ-bench 人机交互协作等 38 组核心评测集，并在真实硬件环境运行验证。
- **🏗️ 工程化**：Monorepo 架构，全流程执行 `pnpm verify`，整合 TypeScript 类型检查、ESLint、Python Ruff、Vitest 与 Pytest 交叉质量门禁。

#### 🦀 [GeminiLink](https://github.com/Azusa010/GeminiLink) — 面向 Gemini Task Mode 的 Rust 本地桥接器

> *基于 Rust + Tokio + Axum 构建的高性能本地文件与受控命令桥接器，专为与 Antigravity 双持开发设计。*

🔗 [源码](https://github.com/Azusa010/GeminiLink) · [English 文档](https://github.com/Azusa010/GeminiLink/blob/main/README_EN.md)

- **⚡ 单二进制与零服务器穿透**：内置本地控制台（`/_ui`），支持 Cloudflare Quick/Named Tunnel 与 SSH 隧道。
- **🔒 防冲突双持机制**：SHA-256 乐观锁（`/write` 与 `/patch` 返回 `409 Conflict` 检测）、原子写入落盘及 Git Worktree 隔离脚本。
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

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white) ![Rust](https://img.shields.io/badge/Rust-000000?style=flat&logo=rust&logoColor=white) ![Vue](https://img.shields.io/badge/Vue-4FC08D?style=flat&logo=vuedotjs&logoColor=white) ![Electron](https://img.shields.io/badge/Electron-47848F?style=flat&logo=electron&logoColor=white)

![Top Langs](https://github-readme-stats.vercel.app/api/top-langs/?username=Azusa010&layout=compact)
