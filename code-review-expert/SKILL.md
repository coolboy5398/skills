---
name: code-review-expert
description: "审查当前 Git 改动，检查设计原则、代码质量、性能和安全风险。用简体中文报告每个问题，先用大白话讲清实际影响，再给出原因和修复建议。"
---

# 代码审查专家

## 审查与表达要求

审查当前 Git 改动，重点关注 SOLID 设计原则、架构、可清理的代码和安全风险。默认只审查，用户明确确认后才修改代码。

- 所有面向用户的文字都用简体中文，包括进度提示、范围确认、报告、行内评论、清理计划和后续选项。引用英文检查清单时，用中文转述。文件路径、代码标识符、命令、优先级编号和工具语法保留原样。
- 每条问题在标题后先写**通俗说明**，用大白话讲清在什么情况下，谁会遇到什么具体问题。篇幅以讲清楚为准，不限句数。简单问题可以一句话说完，复杂问题可以分几句讲清事情的经过和影响，必要时举个贴近实际使用场景的例子。
- 维护类问题可说明以后改代码时容易出什么错。根据代码证据描述影响，尚未证实的后果用“可能”表述。
- 接着写**问题原因**和**修复建议**。指出相关代码做了什么、为什么会造成上述结果，以及具体该怎么改。必要的专业术语首次出现时用中文解释。

## 严重程度

| 级别 | 名称 | 判断依据 | 处理建议 |
|-------|------|-------------|--------|
| **P0** | 严重 | 安全漏洞、数据丢失风险、结果错误 | 必须修复后才能合并 |
| **P1** | 高 | 逻辑错误、严重违反设计原则、性能下降 | 建议合并前修复 |
| **P2** | 中 | 代码难以维护、轻微违反设计原则 | 本次修复或安排后续处理 |
| **P3** | 低 | 代码风格、命名等细节 | 可选改进 |

## Workflow

### 1) Preflight context

- Use `git status -sb`, `git diff --stat`, and `git diff` to scope changes.
- If needed, use `rg` or `grep` to find related modules, usages, and contracts.
- Identify entry points, ownership boundaries, and critical paths (auth, payments, data writes, network).

**Edge cases:**
- **No changes**: If `git diff` is empty, inform user and ask if they want to review staged changes or a specific commit range.
- **Large diff (>500 lines)**: Summarize by file first, then review in batches by module/feature area.
- **Mixed concerns**: Group findings by logical feature, not just file order.

### 2) SOLID + architecture smells

- Load `references/solid-checklist.md` for specific prompts.
- Look for:
  - **SRP**: Overloaded modules with unrelated responsibilities.
  - **OCP**: Frequent edits to add behavior instead of extension points.
  - **LSP**: Subclasses that break expectations or require type checks.
  - **ISP**: Wide interfaces with unused methods.
  - **DIP**: High-level logic tied to low-level implementations.
- When you propose a refactor, explain *why* it improves cohesion/coupling and outline a minimal, safe split.
- If refactor is non-trivial, propose an incremental plan instead of a large rewrite.

### 3) Removal candidates + iteration plan

- Load `references/removal-plan.md` for template.
- Identify code that is unused, redundant, or feature-flagged off.
- Distinguish **safe delete now** vs **defer with plan**.
- Provide a follow-up plan with concrete steps and checkpoints (tests/metrics).

### 4) Security and reliability scan

- Load `references/security-checklist.md` for coverage.
- Check for:
  - XSS, injection (SQL/NoSQL/command), SSRF, path traversal
  - AuthZ/AuthN gaps, missing tenancy checks
  - Secret leakage or API keys in logs/env/files
  - Rate limits, unbounded loops, CPU/memory hotspots
  - Unsafe deserialization, weak crypto, insecure defaults
  - **Race conditions**: concurrent access, check-then-act, TOCTOU, missing locks
- Call out both **exploitability** and **impact**.

### 5) Code quality scan

- Load `references/code-quality-checklist.md` for coverage.
- Check for:
  - **Error handling**: swallowed exceptions, overly broad catch, missing error handling, async errors
  - **Performance**: N+1 queries, CPU-intensive ops in hot paths, missing cache, unbounded memory
  - **Boundary conditions**: null/undefined handling, empty collections, numeric boundaries, off-by-one
- Flag issues that may cause silent failures or production incidents.

### 6) 输出审查报告

按严重程度从高到低分组。同一级别内按功能归类，每条问题都包含下方三项内容。省略没有问题的分组和不适用的章节。

```markdown
## 代码审查摘要

**审查范围**　共审查 X 个文件，涉及 Y 行改动。
**总体结论**　[可以合并 / 需要修改 / 仅提出建议]

---

## 发现的问题

### [级别和中文名称，如 P1 · 高]

- **[文件路径:行号] 简短的中文标题**
  - **通俗说明**　[触发场景和实际影响]
  - **问题原因**　[具体代码和出错原因]
  - **修复建议**　[可执行的修改办法]

---

## 代码清理与后续计划
[列出可以立即删除和需要暂缓删除的代码，说明依据和验证方式。]

## 其他建议
[列出不影响合并的可选改进。]
```

**行内评论**也要先用大白话讲清场景和影响。以下示例仅演示写法，实际审查时按代码证据填写位置、级别和内容。

```
::code-comment{file="src/order.ts" line="42" severity="P1"}
通俗说明　用户点了提交，等了几秒没看到结果，以为没点上，就又点了一次。这样一来，原本只想下一单，却可能生成两笔订单。
问题原因　第一次请求还没返回时，按钮仍能点击，每次点击都会发送下单请求。
修复建议　提交后立即禁用按钮，请求结束后再恢复。
::
```

**未发现问题时**，明确写出“本次审查未发现问题”，说明检查了哪些内容、哪些部分尚未验证，以及仍需关注的风险或建议补充的测试。省略问题列表和修复选项。

### 7) 确认后续操作

发现问题后，汇总各级别的数量，请用户选择后续操作。

```markdown
---

## 下一步

共发现 X 个问题，其中 P0（严重）_ 个、P1（高）_ 个、P2（中）_ 个、P3（低）_ 个。

**接下来希望怎么处理？**

1. 修复全部问题
2. 只修复 P0（严重）和 P1（高）问题
3. 只修复指定问题，请提供问题标题或文件位置
4. 仅审查，保留现有代码

请选择一项，也可以直接说明其他处理要求。
```

**用户明确确认后，才能按确认的范围修改代码。**

## Resources

### references/

| File | Purpose |
|------|---------|
| `solid-checklist.md` | SOLID smell prompts and refactor heuristics |
| `security-checklist.md` | Web/app security and runtime risk checklist |
| `code-quality-checklist.md` | Error handling, performance, boundary conditions |
| `removal-plan.md` | Template for deletion candidates and follow-up plan |
