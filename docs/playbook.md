# Gemini × Codex Collaboration Playbook

A practical engineering guide to running an **Architect (Gemini / Claude) + Worker (Codex CLI) + Independent Reviewer** workflow reliably across real repositories.

---

## 1. Core Philosophy: Separation of Concerns

When one model both designs and writes code in a long conversation:
- Early architectural constraints get diluted by hundreds of tool-output lines.
- The model subconsciously justifies shortcuts it just took.

By splitting the work across **two distinct models and two clean contexts**:
1. **The Architect** keeps a high-signal context focused on requirements, types, interfaces, and review.
2. **The Worker (`codex exec`)** starts with a crystal-clear, zero-noise task specification and executes inside an OS-enforced sandbox.
3. **Git Working Tree** acts as the single source of truth between them.

---

## 2. The 5-Stage Lifecycle in Detail

### Stage 1 — DEFINE (Architect)
- Read the existing code, tests, and build tooling before proposing a plan.
- Lock down every ambiguous decision:
  - Exact file paths to create or modify.
  - Function signatures, types, error contracts, and edge cases.
  - Verification commands (`npm test`, `pytest`, `cargo test`, `tsc --noEmit`).
- If the requirement is big or risky, get user sign-off **before** spawning Codex.

### Stage 2 — COMPOSE (Architect)
Write a self-contained spec into `.codex-tasks/<task-id>-spec.md` using one of the 3 templates in `resources/`:
- `implementation-task.md` — new features and refactors
- `bugfix-task.md` — minimal, surgical bug fixes with regression tests
- `research-task.md` — read-only audits or architectural second opinions

**Golden Rule for Specs**: Write the spec as if handing it to a senior engineer who has never seen your chat history. Include exact file paths and symbol names.

### Stage 3 — SPAWN (Launcher Script)
The wrapper scripts (`scripts/run-codex.ps1` and `scripts/run-codex.sh`) solve four real-world pain points of calling `codex exec` directly:
1. **No shell quoting or truncation bugs**: Pipes the spec over UTF-8 (no BOM) `stdin` (`-`) instead of passing a giant prompt string as a CLI argument.
2. **Structured output capture**: Uses `--output-last-message` so the Architect can read a clean summary file without parsing raw terminal ANSI logs.
3. **Zero Git noise**: Appends `.codex-tasks/` to local `.git/info/exclude` (never touches the repo's tracked `.gitignore`).
4. **Reliable binary discovery**: Finds `codex` even when installed via Codex Desktop or WindowsApps MSIX rather than global `PATH`.

### Stage 4 — REVIEW (Architect)
Never rubber-stamp the worker's summary. Always verify three things:
1. Read `.codex-tasks/<task-id>-summary.md`.
2. Inspect `git status --short` and `git diff` (plus any newly created untracked files).
3. Run tests / typecheck / linter independently.

### Stage 5 — VERDICT (Approve or Rework)
- **Pass**: Summarize the architecture, changed files, and test output to the user. Leave changes unstaged so the user makes the final `git commit`.
- **Fail**: Write exact file/line findings into `.codex-tasks/<task-id>-rework-1.md` and dispatch with `-ResumeLast` / `--resume-last`. Cap automatic rework at **2 rounds** to avoid burning tokens on a misaligned spec.

---

## 3. Common Anti-Patterns (and How to Avoid Them)

| Anti-Pattern | What Goes Wrong | Better Approach |
| :--- | :--- | :--- |
| **Vague spec ("refactor auth nicely")** | Codex invents its own abstractions and touches 15 files. | List exact target files, function signatures, and forbidden files. |
| **Letting Codex `git commit`** | Harder to review diffs; can pollute commit history before approval. | Explicitly forbid `git commit` in every spec; inspect working tree first. |
| **Defaulting to `xhigh` for everything** | Slow turnaround and fast quota burn on trivial edits. | Use `low` for small fixes/tests, `medium` for features, `high`/`xhigh` for tricky logic. |
| **Trusting "all tests pass" blindly** | Worker may have skipped a suite or weakened an assertion. | Always inspect the diff and re-run the real test command yourself. |
| **Endless rework loops** | 4+ rework rounds usually mean the spec itself was underspecified. | Stop after 2 rounds, reassess the architecture, and align with the user. |

---

## 4. Troubleshooting FAQ

### Q: `codex` executable not found on Windows / macOS
- **Fix**: Verify `codex --version` works in your terminal, or check that Codex Desktop is installed. Both `run-codex.ps1` and `run-codex.sh` search `PATH`, standalone installs, and Codex Desktop bundle paths automatically.

### Q: `codex exec` complains about not being inside a Git repository
- **Fix**: Initialize Git in the workspace (`git init -b main && git add . && git commit -m "chore: initial baseline"`). Having a baseline commit is strongly recommended so `git diff` works cleanly. If you intentionally want to run outside Git, pass `-SkipGitCheck` (`--skip-git-check`).

### Q: Chinese / Unicode characters look garbled on Windows
- **Fix**: Always invoke through `scripts/run-codex.ps1`, which forces UTF-8 without BOM on `$OutputEncoding`, `[Console]::InputEncoding`, and `[Console]::OutputEncoding`.

### Q: `.codex-tasks/` shows up in `git status`
- **Fix**: Check `<workspace>/.git/info/exclude` — the script automatically adds `.codex-tasks/` on the first run. If you ran in a Git worktree where `.git` is a file rather than a directory, add `.codex-tasks/` to your global gitignore (`~/.gitignore_global`).
