# Azusa010 👋

[中文版](README.zh.md)

🎓 **Student**  
🔭 Building **AI Agent** systems & developer tooling  
💡 Local-first Agent runtimes: memory, tools, sandboxed execution & real-world evaluation  
📝 Blog: [saki-blog.vercel.app](https://saki-blog.vercel.app/)  
📫 Contact: [m3171470760@gmail.com](mailto:m3171470760@gmail.com)  
✨ Open to internships & collaborations on AI Agent infrastructure

---

### 🌱 Currently

- 🛠️ **Building**: `saki-bot` (local Agent runtime) and `GeminiLink` (Rust bridge for Gemini Task Mode)
- 📚 **Learning**: agent evaluation, RAG & long-term memory
- 🤝 **Looking for**: AI Agent / developer tooling internships and collaborations

---

### 🌟 Featured Projects

#### 🤖 [saki-bot](https://github.com/Azusa010/saki-bot) — Local-First Personal AI Agent

> *A local Agent runtime system for desktop environments.*  
> Built with Electron, TypeScript, and Python, enabling local Agents to safely access system capabilities within a controlled sandbox through strict layered contracts and defense-in-depth security.

🔗 [Source](https://github.com/Azusa010/saki-bot) · [Demo guide](https://github.com/Azusa010/saki-bot/blob/master/docs/DEMO.md) · [Architecture](https://github.com/Azusa010/saki-bot/blob/master/docs/architecture.html)

- **📐 Agent capabilities**: prompt orchestration, status-bar environment injection, and context compression; tiered memory (working / long-term) with Simple Notes / Advanced JSON Cards and episodic / semantic / procedural categories; vector knowledge base with multi-way retrieval.
- **🛠️ Toolchain**: web search, code interpreter, persistent CLI, directory listing, `grep`/`glob`, and an `old string -> new string` file editor with post-edit linter checks; safe parallel execution of side-effect-free tools.
- **🛡️ Eight-layer security pipeline**: `Scope` (task authorization) ➔ `Retriever` (capability retrieval) ➔ `Context` (active task check) ➔ `Alignment` (step ordering) ➔ `Binder + Path-Guard` (validated arguments & path defenses) ➔ `Sidecar` (prompt-injection screening) ➔ `Permission` (user approval + anti-TOCTOU check) ➔ `Idempotency` (safe retries).
- **📊 Real-world evaluation**: end-to-end framework covering daily office tasks, GAIA multi-step reasoning, and τ-bench human–Agent collaboration across 38 core evaluation sets on real hardware.
- **🏗️ Engineering**: monorepo with a unified `pnpm verify` pipeline integrating TypeScript type checking, ESLint, Python Ruff, Vitest, and Pytest.

#### 🦀 [GeminiLink](https://github.com/Azusa010/GeminiLink) — Rust Local Bridge for Gemini Task Mode

> *High-performance local file & controlled command bridge built with Rust, Tokio, and Axum for dual-wielding with Antigravity.*

🔗 [Source](https://github.com/Azusa010/GeminiLink) · [English docs](https://github.com/Azusa010/GeminiLink/blob/main/README_EN.md)

- **⚡ Single binary & zero-server tunneling**: built-in local web console (`/_ui`) with Cloudflare Quick/Named Tunnel and SSH tunnel support.
- **🔒 Conflict-safe dual-wielding**: SHA-256 optimistic locking (`409 Conflict` on `/write` and `/patch`), atomic writes, and Git worktree isolation scripts.
- **🛡️ Defense in depth**: constant-time Bearer token auth with scoped roots and event-bus permissions, canonical `path_guard.rs` protection, allowlisted command execution, and JSONL audit logging.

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

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white) ![Rust](https://img.shields.io/badge/Rust-000000?style=flat&logo=rust&logoColor=white) ![Vue](https://img.shields.io/badge/Vue-4FC08D?style=flat&logo=vuedotjs&logoColor=white) ![Electron](https://img.shields.io/badge/Electron-47848F?style=flat&logo=electron&logoColor=white)

![Top Langs](https://github-readme-stats.vercel.app/api/top-langs/?username=Azusa010&layout=compact)
