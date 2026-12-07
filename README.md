<div align="center">

# Gemini × Codex Collab

**Pair Gemini (or Claude) as your Chief Architect & Reviewer with local OpenAI Codex CLI (`codex exec`) as your Sandboxed Coding Worker — Zero MCP servers, zero middleware, pure Agent Skill + Git diff review.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Agent Skills](https://img.shields.io/badge/Agent_Skills-Compatible-brightgreen.svg)](./SKILL.md)
[![Zero MCP](https://img.shields.io/badge/Middleware-Zero_MCP-orange.svg)](#why-zero-mcp-file-contracts)
[![Platform](https://img.shields.io/badge/Platform-Windows_%7C_macOS_%7C_Linux-lightgrey.svg)](#installation)

**[English](./README.md)** · **[简体中文](./README.zh-CN.md)** · **[Playbook](./docs/playbook.md)** · **[Prompt Library](./docs/prompts.md)** · **[End-to-End Walkthrough](./docs/walkthrough.md)**

</div>

---

## Why Dual-Model Collaboration?

Every frontier model has a sweet spot. Asking a single agent to explore a large repo, design the architecture, write 400 lines of code, and objectively review its own work often leads to **context drift** and **self-confirmation bias**.

**`gemini-codex-collab`** splits the workflow into a strict **Architect + Worker + Reviewer** loop using nothing more than a standard Agent Skill (`SKILL.md`), file-based contracts, and official `codex exec`:

- **Primary Agent (Gemini / Antigravity / Claude)** — Owns repo-wide research, architectural decisions, exact file boundaries, and **independent `git diff` + test acceptance**. Never touches production source files directly.
- **Worker Agent (Local OpenAI Codex CLI)** — Receives a self-contained spec file via UTF-8 `stdin`, implements inside `--sandbox workspace-write`, runs self-checks, and leaves all edits unstaged in the working tree.
- **Closed-Loop Rework** — If the primary agent's diff inspection or test run catches a flaw, it writes line-specific review feedback and resumes the exact Codex session (`codex exec resume --last`) for targeted fixes.

```mermaid
flowchart LR
    U[User Requirement] --> A[Primary Agent<br/>Gemini / Antigravity / Claude]
    A -->|1. DEFINE & COMPOSE| S[".codex-tasks/<id>-spec.md<br/>(Architecture + File Scope)"]
    S -->|2. SPAWN via UTF-8 stdin| C["OpenAI Codex CLI<br/>codex exec --sandbox workspace-write"]
    C -->|Edits unstaged in repo| W[(Git Working Tree)]
    C -->|3. --output-last-message| R[".codex-tasks/<id>-summary.md"]
    W --> G{4. Independent Review Gate<br/>git diff + tests + lint}
    R --> G
    G -->|Fail: max 2 rounds| F[".codex-tasks/<id>-rework.md<br/>codex exec resume --last"]
    F --> C
    G -->|Pass| D[Verified Changes Ready<br/>for User Review / Commit]
```

---

## Why Zero-MCP File Contracts?

| Dimension | Single-Agent Coding | MCP Bridge / Multi-Agent Framework | `gemini-codex-collab` (This Repo) |
| :--- | :--- | :--- | :--- |
| **Setup Complexity** | None | Node/Python daemon, MCP config, API keys | **1 `git clone`**, uses existing `codex login` |
| **Cross-Model Review** | Weak (reviews its own code) | Varies | **Strict independent `git diff` + test gate** |
| **Windows / CJK Safety** | N/A | Often breaks on shell escaping | **UTF-8 no-BOM `stdin` piping** (zero truncation) |
| **Git Hygiene** | Clean | Often leaves temp files | Auto-adds `.codex-tasks/` to `.git/info/exclude` |
| **Per-Task Cost Control** | Fixed | Usually fixed | Per-dispatch `-Model` & `-ReasoningEffort` |
| **Client Lock-In** | Tied to 1 IDE/CLI | Tied to MCP host | Works in **Antigravity, Gemini CLI, Claude Code, Cursor** |

---

## Key Features

- **Universal Agent Skill**: Drop `SKILL.md` into Google Antigravity, Gemini CLI, Claude Code, Cursor, or any Agent Skills-compatible host.
- **Zero Middleware**: Pure `SKILL.md` + native PowerShell (`run-codex.ps1`) and Bash (`run-codex.sh`) wrappers over official `codex exec`.
- **Per-Task Model & Reasoning Control**: Dial Codex's thinking effort (`minimal` | `low` | `medium` | `high` | `xhigh` | `max` | `ultra`) per task without mutating `~/.codex/config.toml`.
- **Clean Git Hygiene**: Automatically registers `.codex-tasks/` in local `.git/info/exclude` — never dirties `git status` or modifies your committed `.gitignore`.
- **Smart Binary Discovery**: Automatically finds `codex` across `PATH`, standalone installs, npm global, OpenAI Codex Desktop app (Windows & macOS), and WindowsApps MSIX installs.
- **Session-Preserving Rework**: Failed acceptance gates resume the exact Codex session (`resume --last`) with file/line feedback (capped at 2 rounds to prevent infinite loops).

---

## Prerequisites

1. **Primary Agent**: [Google Antigravity](https://antigravity.google/), [Gemini CLI](https://github.com/google-gemini/gemini-cli), [Claude Code](https://docs.anthropic.com/en/docs/claude-code), Cursor, or any tool that supports Agent Skills (or follow the [Playbook](./docs/playbook.md) manually).
2. **Worker CLI**: [OpenAI Codex CLI](https://github.com/openai/codex) installed and authenticated (`codex login` or via the Codex desktop app).
3. **Git**: Target project initialized with `git` (with at least one baseline commit for clean `git diff` review).

---

## Installation

Choose your primary agent client below:

### Google Antigravity (Global — Recommended)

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
# Global
git clone https://github.com/woainiaki13/gemini-codex-collab.git ~/.gemini/skills/codex-worker
chmod +x ~/.gemini/skills/codex-worker/scripts/run-codex.sh
```

### Claude Code

```bash
# Global
git clone https://github.com/woainiaki13/gemini-codex-collab.git ~/.claude/skills/codex-worker
chmod +x ~/.claude/skills/codex-worker/scripts/run-codex.sh
```

### Workspace-Only (Works in Antigravity, Cursor, Codex, etc.)

```bash
git clone https://github.com/woainiaki13/gemini-codex-collab.git .agents/skills/codex-worker
```

---

## Quick Start

Start a new session in your primary agent and prompt naturally:

```text
Use codex-worker: inspect src/api/users.ts, design a cursor-based pagination refactor,
confirm the plan with me, delegate implementation to Codex, and independently review
the git diff and unit tests.
```

Control thinking effort on the fly to save quota:

```text
Use codex-worker to fix the null-check bug in auth.ts; dispatch to Codex with `low`
reasoning effort since the fix is straightforward.
```

```text
Design the concurrent job scheduler architecture and dispatch to Codex with `xhigh`
reasoning effort.
```

> Want more ready-to-use prompts? See the **[Prompt Library](./docs/prompts.md)**.

---

## Reasoning Effort Budget Matrix

Save Codex usage limits by matching `-ReasoningEffort` (`--reasoning-effort`) to task complexity:

| Task Type | Recommended Effort | Sandbox Mode | Why |
| :--- | :--- | :--- | :--- |
| Boilerplate, small bugfix, test additions | `low` | `workspace-write` | Fast turnaround, minimal token spend |
| Standard feature / multi-file refactor | `medium` (or default) | `workspace-write` | Balanced quality and speed |
| Complex concurrency, security, tricky bugs | `high` / `xhigh` | `workspace-write` | Deep multi-step verification before editing |
| Read-only codebase audit / second opinion | `medium` / `high` | `read-only` | Safe exploration with zero file mutations |

---

## Documentation

- **[Playbook (`docs/playbook.md`)](./docs/playbook.md)** — Deep dive into the 5-stage lifecycle, architectural rules, anti-patterns, and troubleshooting FAQ.
- **[Prompt Library (`docs/prompts.md`)](./docs/prompts.md)** — Copy-paste English & Chinese prompts for features, bugfixes, refactors, audits, and rework.
- **[End-to-End Walkthrough (`docs/walkthrough.md`)](./docs/walkthrough.md)** — A complete annotated trace from Spec → Codex execution → Diff review → Rework → Approval.

---

## Repository Structure

```text
gemini-codex-collab/
├── SKILL.md                        # Cross-client Agent Skill & 5-stage review protocol
├── scripts/
│   ├── run-codex.ps1               # Windows PowerShell headless launcher
│   └── run-codex.sh                # macOS / Linux Bash headless launcher
├── resources/
│   ├── implementation-task.md      # Feature & refactoring spec template
│   ├── bugfix-task.md              # Root-cause & surgical bugfix template
│   └── research-task.md            # Read-only audit & second-opinion template
├── docs/
│   ├── playbook.md                 # Full workflow guide & troubleshooting FAQ
│   ├── prompts.md                  # Copy-paste prompt library (EN + ZH)
│   └── walkthrough.md              # Complete annotated end-to-end example
├── README.md                       # English documentation
├── README.zh-CN.md                 # Chinese documentation
└── LICENSE                         # MIT License
```

---

## Credits & License

Delegation lifecycle inspired by [khanhbkqt/spawn-agent](https://github.com/khanhbkqt/spawn-agent), redesigned as a zero-middleware cross-client Agent Skill for modern Gemini + `codex exec` workflows.

Released under the [MIT License](./LICENSE). If this workflow saves you time or tokens, consider giving the repo a ⭐!
