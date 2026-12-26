---
name: brainstorm
description: "通过对话澄清尚未定型的 idea，结合现有 codebase facts，用同一真实 case 并排比较 alternatives 并收敛 design direction。Use when the user asks to brainstorm, explore options, shape a vague feature or project, or make a design decision before implementation; not for clear implementation requests, bug fixes, or factual codebase questions."
---

# Brainstorm

把尚未定型的 idea 收敛为用户能够判断的 design direction。先理解现状，再讨论未来；默认只对话，不写 code、plan 或 commit。比较 alternatives 时禁止只用 prose：选定一个 concrete real example/case，把 2–5 个候选方案并排展开。

## Boundary

- 用户已经明确目标、behavior 和约束时，直接开始 implementation，不强制 brainstorm。
- 用户只询问现有 codebase 事实时，只读回答，不展开未来 design。
- 只有真正影响 scope、behavior、compatibility、cost 或 risk 的 choice 才交给用户。

## Flow

### 1. 建立 current-state facts

对已有项目，读根 README、与 idea 直接相关的最小源码和现有行为：

- 能从仓库确认的事实不要询问用户。
- 区分 confirmed fact、reasonable inference 和 product choice。

没有现有代码时，从用户目标、约束和 success criteria 开始，不虚构 architecture。

### 2. 定义 problem

先用简短 big picture 重述：要解决的 user problem、已确认的 scope 和 constraint、仍会改变 design 的 unknown、可观察的 success criteria。

如果 idea 包含多个可独立交付的 subsystem，先拆分边界与顺序，只对第一个可决策 scope 继续 brainstorm。

### 3. 澄清 material choice

- 每轮最多询问一个最关键的 product question。
- 优先给出 2–3 个互斥 option，说明每个 option 会改变什么。
- 不把 naming、内部 helper、library preference 等低风险 implementation choice 交给用户。

### 4. 比较 alternatives

只有存在真实 alternatives 时才比较。不要为了凑数量制造伪方案。

禁止只用 prose 对比。必须：

1. 选定 **一个** concrete real example/case（真实输入、真实页面、真实失败路径或仓库里已有的行为）。
2. 在这个同一 case 上并排展开 **2–5** 个 distinct candidate approaches。
3. 每个方案给出可立刻判断的可视化：diagram、mockup，或 concrete input→output trace。
4. 先给 recommendation 和核心理由，再让 human 从并排结果里直接看出什么 work、什么 feels wrong。

示例（同一 case：`POST /login` 密码错误）：

```text
Case: email=a@ex.com, password=wrong

A  inline error          B  toast                 C  lock after N fails
┌─────────────────┐      ┌─────────────────┐      ┌─────────────────┐
│ email  [a@ex]   │      │ email  [a@ex]   │      │ email  [a@ex]   │
│ pass   [****]   │      │ pass   [****]   │      │ pass   [****]   │
│ 密码错误         │      │ [Login]         │      │ 还可试 2 次      │
│ [Login]         │      └─────────────────┘      │ [Login]         │
└─────────────────┘      ⚠ 登录失败（3s 消失）     └─────────────────┘
```

### 5. 收敛 design direction

从 big picture 到 detail 展开。只覆盖当前需要的部分：goal / non-goal、user-visible behavior、system boundary、data flow 与风险。

### 6. 自然 handoff

- 默认在 conversation 中返回 design conclusion，不创建或修改任何 project file。
- 用户明确要求保存时，写入用户指定位置；未指定则先问，不自行新增 document convention。
- 用户确认要创建或更新 Skill 时，按 [`skill-creator`](../skill-creator/SKILL.md) 在同一任务中继续。
- 用户确认实施时，在同一任务中直接改代码，复用已确认 decision，不要求再调用 Skill。
- 交付 design 给 human 判断时，按 [`ai-output-review`](../ai-output-review/SKILL.md) 组织 review 包。

## Output

先返回一段 design big picture，再按需包含 Current facts、同一 case 上的 side-by-side Alternatives、Recommendation、Decisions、Validation。

不要输出内部 Skill 编排或 mandatory checklist。

## Anti-patterns

- 把 brainstorm 设为所有开发任务的强制前置。
- 询问可以从 README 或代码找到的事实。
- 只用 prose 比较 alternatives，不给同一真实 case 的并排例子。
- 未经用户要求自动写 design doc、plan 或 commit。
- 用户只想探索时擅自开始 implementation。
