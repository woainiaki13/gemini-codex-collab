<div align="center">

# Gemini × Codex Collab

**让 Gemini（或 Claude / Antigravity）担任首席架构师与代码审查员，指挥本地 OpenAI Codex CLI（`codex exec`）在沙盒中写代码 — 零 MCP 桥接、零中间件、纯原生 Agent Skill + Git Diff 客观验收闭环。**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Agent Skills](https://img.shields.io/badge/Agent_Skills-Compatible-brightgreen.svg)](./SKILL.md)
[![Zero MCP](https://img.shields.io/badge/Middleware-Zero_MCP-orange.svg)](#为什么不用-mcp-而用文件契约)
[![Platform](https://img.shields.io/badge/Platform-Windows_%7C_macOS_%7C_Linux-lightgrey.svg)](#快速安装)

**[English](./README.md)** · **[简体中文](./README.zh-CN.md)** · **[实战手册](./docs/playbook.md)** · **[Prompt 话术库](./docs/prompts.md)** · **[端到端案例](./docs/walkthrough.md)**

</div>

---

## 为什么要做双模型协作？

不同顶级模型擅长软件工程的不同阶段。如果把「读代码、定架构、写几百行实现、自己审自己」全部塞给同一个 Agent，很容易出现**上下文漂移**和**自我确认偏见**（自己写的 Bug 自己看不出来）。

**`gemini-codex-collab`** 利用原生 Agent Skill 机制 + 文件契约 + 官方 `codex exec`，建立了一套干净的 **架构师 + 施工员 + 审查员** 分工闭环：

- **主模型（Gemini / Antigravity / Claude）**：负责全局代码调研、敲定架构方案、划定允许修改的文件边界，并在施工后**亲自审查 `git diff` 并运行测试**。严禁主模型直接改业务源码。
- **施工模型（本地 OpenAI Codex CLI）**：通过 UTF-8 无 BOM 标准输入流接收结构化任务单，在 `--sandbox workspace-write` 沙盒中写代码、跑自检，严禁自动 `git commit`，把所有改动留在工作区等待验收。
- **闭环打回返工**：只要主模型在 `git diff` 或测试中发现问题，立刻生成带精确行号的返工单，通过 `codex exec resume --last` 续接同一 Codex 会话精准修复。

```mermaid
flowchart LR
    U[用户需求] --> A[主模型架构师<br/>Gemini / Antigravity / Claude]
    A -->|1. 调研与设计| S[".codex-tasks/<id>-spec.md<br/>(架构方案 + 文件边界)"]
    S -->|2. UTF-8 stdin 派发| C["OpenAI Codex CLI<br/>codex exec --sandbox workspace-write"]
    C -->|改动留在工作区不提交| W[(Git 工作区)]
    C -->|3. --output-last-message| R[".codex-tasks/<id>-summary.md"]
    W --> G{4. 独立验收关卡<br/>git diff + 单测 + Lint}
    R --> G
    G -->|不通过: 最多返工 2 轮| F[".codex-tasks/<id>-rework.md<br/>codex exec resume --last"]
    F --> C
    G -->|通过| D[验收通过<br/>交由用户终审或 Commit]
```

---

## 为什么不用 MCP，而用文件契约？

| 维度 | 单模型硬干 | MCP 桥接 / 多 Agent 框架 | `gemini-codex-collab`（本方案） |
| :--- | :--- | :--- | :--- |
| **配置成本** | 无 | 要起 Node/Python 服务、配 MCP、配 API Key | **一行 `git clone`**，直接复用本地 `codex login` |
| **交叉审查质量** | 弱（自己审自己） | 取决于实现 | **强制独立审 `git diff` + 跑真实单测** |
| **Windows / 中文兼容性** | 无 | 命令行参数转义经常截断/乱码 | **UTF-8 无 BOM `stdin` 管道喂给 Codex** |
| **Git 仓库洁癖** | 干净 | 容易残留临时文件 | 自动把 `.codex-tasks/` 写入 `.git/info/exclude` |
| **单次额度控制** | 固定 | 通常固定 | 每次派发独立指定 `-Model` 和 `-ReasoningEffort` |
| **客户端绑定** | 绑定单一工具 | 绑定 MCP 宿主 | 通用 **Antigravity / Gemini CLI / Claude Code / Cursor** |

---

## 核心特性

- **多端通用 Agent Skill**：标准 `SKILL.md` 格式，同时兼容 Google Antigravity、Gemini CLI、Claude Code、Cursor 等所有支持 Agent Skills 的客户端。
- **零中间件**：只有 `SKILL.md` + 原生 PowerShell（`run-codex.ps1`）和 Bash（`run-codex.sh`）脚本，直接调用官方 `codex exec`。
- **按任务精细控制思考强度**：每次派发可单独传入 `-ReasoningEffort`（`minimal` / `low` / `medium` / `high` / `xhigh` / `max` / `ultra`），不污染全局 `~/.codex/config.toml`。
- **极致的 Git 洁癖**：自动把 `.codex-tasks/` 追加到本地 `.git/info/exclude`，绝不污染 `git status`，也不改动项目提交的 `.gitignore`。
- **自动寻址 Codex 可执行文件**：支持从 `PATH`、独立安装包、npm 全局、Windows / macOS 版 Codex Desktop 客户端及 WindowsApps MSIX 自动探测 `codex`。
- **带记忆的返工机制**：验收不通过时自动使用 `resume --last` 续接上下文返工，并限制最多 2 轮，防止死循环烧额度。

---

## 前置条件

1. **主客户端**：[Google Antigravity](https://antigravity.google/)、[Gemini CLI](https://github.com/google-gemini/gemini-cli)、[Claude Code](https://docs.anthropic.com/en/docs/claude-code)、Cursor 或任意支持 Agent Skills 的工具。
2. **施工客户端**：已安装并登录本地 [OpenAI Codex CLI](https://github.com/openai/codex)（`codex login` 或通过 Codex 桌面端登录）。
3. **Git**：目标项目已初始化 Git（且至少有一次基础 commit，方便 `git diff` 逐行审查）。

---

## 快速安装

按你使用的主客户端选择对应命令：

### Google Antigravity（全局生效，推荐）

```powershell
# Windows (PowerShell)
git clone https://github.com/woainiaki13/gemini-codex-collab.git "$HOME\.gemini\config\skills\codex-worker"
```

```bash
# macOS / Linux
git clone https://github.com/woainiaki13/gemini-codex-collab.git ~/.gemini/config/skills/codex-worker
chmod +x ~/.gemini/config/skills/codex-worker/scripts/run-codex.sh
```

### Gemini CLI

```bash
git clone https://github.com/woainiaki13/gemini-codex-collab.git ~/.gemini/skills/codex-worker
chmod +x ~/.gemini/skills/codex-worker/scripts/run-codex.sh
```

### Claude Code

```bash
git clone https://github.com/woainiaki13/gemini-codex-collab.git ~/.claude/skills/codex-worker
chmod +x ~/.claude/skills/codex-worker/scripts/run-codex.sh
```

### 仅当前项目生效（Antigravity / Cursor / Codex 等通用）

```bash
git clone https://github.com/woainiaki13/gemini-codex-collab.git .agents/skills/codex-worker
```

---

## 日常使用示例

新开一个对话，直接用自然语言触发即可：

```text
用 codex-worker 模式：先帮我分析 src/api/users.ts 并设计游标分页重构方案，
方案跟我确认后派发给 Codex 写代码，改完你亲自审 git diff 并跑单测验收。
```

按任务难度动态控制思考强度，省额度又提速：

```text
用 codex-worker 修一下 auth.ts 的空指针 Bug；改动很明确，派发给 Codex 时思考强度用 low 就行。
```

```text
帮我设计一下并发调度器的架构，写好 spec 后派发给 Codex，思考强度开到 xhigh。
```

> 更多开箱即用的话术模板请查看 **[Prompt 话术库](./docs/prompts.md)**。

---

## 思考强度分级省额度指南

| 任务类型 | 建议思考强度 | 沙盒模式 | 原因 |
| :--- | :--- | :--- | :--- |
| 样板代码、简单修 Bug、补单测 | `low` | `workspace-write` | 响应快、省额度 |
| 常规功能开发 / 多文件重构 | `medium`（或默认） | `workspace-write` | 速度与质量最均衡 |
| 复杂并发、安全逻辑、疑难杂症 | `high` / `xhigh` | `workspace-write` | 修改前深度推理，减少返工 |
| 只读代码审计 / 第二意见调研 | `medium` / `high` | `read-only` | 零文件修改风险，安全排查 |

---

## 进阶文档

- **[深度实战手册 (`docs/playbook.md`)](./docs/playbook.md)** — 五阶段生命周期详解、架构规范、常见反模式与排错 FAQ。
- **[Prompt 话术库 (`docs/prompts.md`)](./docs/prompts.md)** — 中英文复制即用 Prompt 模板。
- **[端到端完整案例 (`docs/walkthrough.md`)](./docs/walkthrough.md)** — 完整展示一次从 Spec → Codex 施工 → Diff 审查 → 返工 → 验收通过的全过程。

---

## 致谢与协议

本项目的五阶段派发思路受 [khanhbkqt/spawn-agent](https://github.com/khanhbkqt/spawn-agent) 启发，针对现代 Gemini + `codex exec` 协作流重构为零中间件、跨客户端的原生 Agent Skill。

基于 [MIT License](./LICENSE) 开源。如果这套协作流帮到了你，欢迎点个 ⭐ Star 支持一下！
