---
name: ai-output-review
description: "把 AI 生成的 idea、plan、code change 或 deliverable 整理成 human 可核验的 review 包。Use when presenting AI-generated ideas, plans, code changes, or deliverables for human review; not for silent implementation, private scratch notes, or unverified status updates."
---

# AI Output Review

把即将交给 human 的 AI 产出收成三块：可核验结论、一个真实 case 的图形/具体例子、以及最需要 human judgment 的风险点。缺任何一块都不要提交 review。

## Boundary

- 触发：准备把 idea、plan、code change、design 或 deliverable 交给 human review。
- 不触发：仍在探索、尚未形成可判断产出；或只回答已有 codebase 事实。
- 证据核验走 [`verify-evidence`](../verify-evidence/SKILL.md)。本 Skill 负责把核验结果组织成 review 包。

## Flow

### 1. Summary + Hard Evidence + Boundaries

先给 concise 结论。每条 claim 必须能落到至少一种证据：

- 实际运行的 command、exit status、关键 output
- 本次 diff
- `file:line`

然后强制给出 **Boundaries, Assumptions & Unverified**：假设了什么、什么在范围外、什么没有验证。没有这块，review 包不完整。

### 2. Graphical / Concrete Example

至少给出一个真实 case 的具体例子，让 human 能直接看见差异：

- before/after 对比
- 真实执行产物、screenshot 或 diagram
- 同一 concrete case 上 2–5 个候选方案的 side-by-side 对比

按内容选择 Mermaid、ASCII/SVG 或 rendered image。Design、architecture、UI、data flow 禁止只用文字墙。

### 3. Review Focus

明确点出 1–3 个最高风险 decision 或 trade-off，说明为什么这里需要 human judgment，以及选错会改变什么。

## Output

按这个顺序返回：

1. Summary（每条 claim 带 hard evidence）
2. **Boundaries, Assumptions & Unverified**
3. Graphical / Concrete Example
4. Review Focus（1–3 项）

不要把内部 checklist 转交给 human 执行。

## Anti-patterns

- 用 “tests passed” 或 agent self-report 代替 command/output、diff、`file:line`。
- 省略 **Boundaries, Assumptions & Unverified**。
- 用长篇 prose 代替真实 case 的图形或并排对比。
- 把所有 decision 都标成需要 human 看，淹没真正高风险项。
