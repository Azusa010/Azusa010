# Azusa010 👋

[中文版](README.zh.md)

🎓 **Student**  
🔭 Building **AI Agent** systems & developer tooling  
📝 Blog: [saki-blog.vercel.app](https://saki-blog.vercel.app/)

---

### 🌟 Featured Projects

#### 🤖 [saki-bot](https://github.com/Azusa010/saki-bot) — Local-First Personal AI Agent

> *A local Agent runtime system for desktop environments.*  
> Built with Electron, TypeScript, and Python, enabling local Agents to safely access system capabilities within a controlled sandbox through strict layered contracts and defense-in-depth security.

- **📐 Agent Capabilities**
  - **Context engineering**: Prompt orchestration, status bar environment injection, and context compression.
  - **User memory & knowledge base**: Tiered memory design (working & long-term memory), Simple Notes / Advanced JSON Cards formats, episodic / semantic / procedural memory categories, and vector knowledge base with multi-way retrieval.
  - **Tools**: Web search, code interpreter, persistent CLI, directory listing, `grep`/`glob`, and an `old string -> new string` file editor with post-edit linter/syntax checks and parallel tool execution.
  - **Coding capabilities**: Offloading precise calculations and strict logical reasoning to code tools, code-guided tool parameter generation, A2UI-style generative UI rendering, and agent-authoring workflows.
- **🛡️ Five-Layer Security Policy Chain**
  - Tool calls pass through: `Scope` (task authorization) ➔ `Retriever` (capability retrieval) ➔ `Binder` (parameter validation & path resolution) ➔ `Executor` (policy evaluation) ➔ `Path-Guard` (normalization & symlink escape protection).
- **📊 Real-World Evaluation**
  - End-to-end evaluation framework covering **daily office tasks, GAIA multi-step reasoning, and τ-bench human-Agent collaboration** across 38 core evaluation sets on real hardware.
- **🏗️ Engineering**
  - Monorepo with a unified `pnpm verify` pipeline integrating TypeScript type checking, ESLint, Python Ruff, Vitest, and Pytest.

#### 🦀 [GeminiLink](https://github.com/Azusa010/GeminiLink) — Rust Local Bridge for Gemini Task Mode

> *High-performance local file & controlled command bridge built with Rust, Tokio, and Axum for dual-wielding with Antigravity.*

- **⚡ Single Binary & Zero-Server Tunneling**: Built-in local web console (`/_ui`) with Cloudflare Quick/Named Tunnel and SSH tunnel support.
- **🔒 Conflict-Safe Dual-Wielding**: SHA-256 optimistic locking (`409 Conflict` detection on `/write` and `/patch`), atomic file writes, and Git worktree isolation scripts.
- **🛡️ Defense-in-Depth Security**: Constant-time Bearer token auth with scoped roots and event-bus permissions, canonical `path_guard.rs` protection, allowlisted command execution, and JSONL audit logging.

---

### 🤝 Open Source Contributions

- **[langgenius/dify](https://github.com/langgenius/dify/pull/44158)** — Refactor Tencent trace unit tests to remove redundant casts (`Merged`)
- **[Arize-ai/phoenix](https://github.com/Arize-ai/phoenix/pull/17001)** — Refactor `evals` module (`wrapper.py` ➔ `llm.py`) with backward-compatibility shim (`Merged`)
- **[Abel-ai-lab/Andrey](https://github.com/Abel-ai-lab/Andrey/pull/1271)** & **[#1264](https://github.com/Abel-ai-lab/Andrey/pull/1264)** — Add test coverage for measurement docstring examples and metric error cases (`Merged`)

---

### 💻 More Projects

- **[SakiFlow](https://github.com/Azusa010/SakiFlow)**: An AI workflow platform frontend built with Vue 3, TypeScript, Pinia, and Monaco Editor.
- **[SakiVault](https://github.com/Azusa010/SakiVault)**: A modern desktop anime media center built with Vue 3, TypeScript, Electron, and the Bangumi API.
- **[SakiBlog](https://github.com/Azusa010/SakiBlog)**: Personal technical blog built with Vue ([Live Site](https://saki-blog.vercel.app/)).

---

### 🛠️ Tech Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)

![Top Langs](https://github-readme-stats.vercel.app/api/top-langs/?username=Azusa010&layout=compact)
