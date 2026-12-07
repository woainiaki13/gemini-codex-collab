# End-to-End Walkthrough

This walkthrough shows a complete real-world cycle of **Gemini (Architect/Reviewer) + Codex CLI (Worker)** refactoring a REST endpoint to cursor-based pagination, including a realistic rework round caught by the review gate.

---

## Step 1: User Prompt

> *"Use `codex-worker`: refactor `src/api/users.ts` from offset pagination to cursor-based pagination, confirm the plan first, delegate coding to Codex, and verify the diff + tests."*

---

## Step 2: Architect Researches & Writes Spec (`.codex-tasks/001-cursor-pagination-spec.md`)

After reading `src/api/users.ts`, `src/db/userRepo.ts`, and `tests/users.test.ts`, the primary agent gets user approval and writes a tight spec:

```markdown
# Implementation Task Specification: 001-cursor-pagination

## 1. Objective
Replace offset-based pagination in `GET /api/users` with opaque base64url cursor-based pagination ordered by `(created_at DESC, id DESC)`.

## 2. Scope & File Boundaries
- **Files to Create / Modify**:
  - `src/api/users.ts` — parse `cursor` and `limit` (default 20, max 100), return `{ items, nextCursor }`
  - `src/db/userRepo.ts` — add keyset query using `(created_at, id) < (cursorCreatedAt, cursorId)`
  - `tests/users.test.ts` — add tests for invalid cursor (400), boundary limit, and multi-page traversal
- **Strict Constraints**:
  - Do NOT modify database migrations or unrelated routes.
  - Do NOT run `git commit`, `git push`, or `git reset --hard`.

## 3. Architectural Design
1. Cursor format: base64url-encoded JSON `{ "createdAt": string, "id": string }`.
2. Fetch `limit + 1` rows; if `rows.length > limit`, slice to `limit` and encode the last returned item as `nextCursor`, else `nextCursor: null`.
3. Invalid base64url or malformed JSON cursor must return HTTP `400` with `{ error: "Invalid cursor" }`.

## 4. Self-Verification Requirements
npm run typecheck && npm test -- tests/users.test.ts
```

---

## Step 3: Spawn Local Codex CLI

The primary agent invokes the wrapper script:

```bash
bash ~/.gemini/config/skills/codex-worker/scripts/run-codex.sh \
  --work-dir "/path/to/my-app" \
  --spec-file "/path/to/my-app/.codex-tasks/001-cursor-pagination-spec.md" \
  --summary-file "/path/to/my-app/.codex-tasks/001-cursor-pagination-summary.md" \
  --sandbox workspace-write \
  --reasoning-effort medium
```

Codex edits the three files inside the sandbox, runs `npm run typecheck && npm test`, and writes `.codex-tasks/001-cursor-pagination-summary.md`.

---

## Step 4: Independent Review Gate Catches a Subtle Bug

The primary agent reads the summary, then runs `git diff` itself and spots an edge case:

- In `src/api/users.ts:42`, `decodeCursor()` checks `JSON.parse(...)` inside `try/catch`, **but forgets to validate that `parsed.createdAt` and `parsed.id` are non-empty strings**. A valid base64url string encoding `{}` would bypass the `400` check and produce a SQL error.

---

## Step 5: Session-Preserving Rework (`--resume-last`)

The primary agent writes `.codex-tasks/001-cursor-pagination-rework-1.md`:

```markdown
# Rework Feedback: 001-cursor-pagination (Round 1)

1. `src/api/users.ts:42` (`decodeCursor`): validate that `typeof parsed?.createdAt === "string" && parsed.createdAt.length > 0 && typeof parsed?.id === "string" && parsed.id.length > 0`; otherwise throw `InvalidCursorError` (HTTP 400).
2. `tests/users.test.ts`: add a test passing base64url-encoded `"{}"` as `cursor` and assert HTTP `400`.
3. Re-run `npm run typecheck && npm test -- tests/users.test.ts`.
```

Then resumes the exact Codex session:

```bash
bash ~/.gemini/config/skills/codex-worker/scripts/run-codex.sh \
  --work-dir "/path/to/my-app" \
  --spec-file "/path/to/my-app/.codex-tasks/001-cursor-pagination-rework-1.md" \
  --summary-file "/path/to/my-app/.codex-tasks/001-cursor-pagination-rework-1-summary.md" \
  --sandbox workspace-write \
  --resume-last
```

---

## Step 6: Final Verification & Handover

The primary agent re-inspects `git diff`, runs `npm run typecheck && npm test` independently, confirms 100% pass, and reports concisely to the user that the unstaged changes are ready for final review and `git commit`.
