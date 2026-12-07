# Copy-Paste Prompt Library

Ready-to-use prompts to trigger the `codex-worker` collaboration workflow in Google Antigravity, Gemini CLI, Claude Code, or Cursor.

---

## English Prompts

### 1. Plan First, Then Delegate Feature
```text
Use codex-worker: inspect <target-dir> and design <feature>.
Show me the architecture and file boundaries first. Once I approve,
write the spec, delegate implementation to Codex, and independently
review the git diff and test suite before reporting back.
```

### 2. Fast & Cheap Surgical Bugfix (`low` effort)
```text
Use codex-worker to investigate and fix <bug description> in <file>.
Keep the fix minimal with a regression test. Dispatch to Codex with
`low` reasoning effort and verify the diff + tests yourself.
```

### 3. Heavy-Duty Architecture / Concurrency (`xhigh` effort)
```text
Use codex-worker: design a thread-safe <component> with clear error
handling and edge-case coverage. Dispatch the spec to Codex with
`xhigh` reasoning effort, then perform a strict line-by-line review.
```

### 4. Read-Only Second Opinion / Security Audit
```text
Use codex-worker in read-only mode (`read-only` sandbox) to audit
<module> for race conditions, auth bypasses, and unhandled errors.
Synthesize Codex's findings with your own analysis and give me a
prioritized fix list.
```

### 5. UI Implementation with Reference Mockup
```text
Use codex-worker to implement the dashboard layout in <target-file>.
Attach <path/to/mockup.png> via `-Image` when dispatching to Codex,
then inspect the diff and verify the build passes.
```

---

## 中文提示词模板

### 1. 先出方案确认，再派发功能开发
```text
用 codex-worker 模式：先调研 <目录/文件>，设计 <功能需求> 的实现方案和文件修改边界，
先发我确认。确认后再写任务单派发给 Codex 施工，改完你亲自审 git diff 并跑测试验收。
```

### 2. 轻量精准修 Bug（`low` 思考强度省额度）
```text
用 codex-worker 修一下 <文件> 里 <Bug 现象> 的问题：
要求改动最小化并补一条回归测试，派发给 Codex 时思考强度用 `low`，改完你审 diff 并跑测试。
```

### 3. 硬核重构 / 并发调度（`xhigh` 高强度推理）
```text
用 codex-worker 模式：先帮我梳理 <模块> 的重构方案，重点考虑边界条件和并发安全；
派发给 Codex 时思考强度开到 `xhigh`，施工完成后逐行审查 git diff 并独立验收。
```

### 4. 只读代码审计 / 第二意见（零修改风险）
```text
用 codex-worker 的只读模式（`read-only` 沙盒），让 Codex 独立审计 <模块> 的潜在安全漏洞、
性能瓶颈和异常分支，然后结合你自己的判断给我一份按优先级排序的改进清单。
```

### 5. 附带设计稿/截图派发前端改动
```text
用 codex-worker 实现 <页面/组件> 的 UI 调整，派发给 Codex 时通过 `-Image` 附上
<设计稿路径.png>，改完后检查 diff 并验证构建通过。
```
