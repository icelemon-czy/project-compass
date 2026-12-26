# Project Compass

给 coding agent 用的轻量工作约定：结论必须可核验，设计必须可看见，重复错误必须左移成可执行检查。

维护 agent-facing document 时，动词用中文，核心名词用 English。先给 big picture，再展开细节。同一 fact 只维护一处。

## Iron laws

1. **Claims bind to hard evidence**  
   每条结论对应真实 command/output、diff，或 `file:line`。每次交付必须包含 **Boundaries, Assumptions & Unverified**，写明假设、范围外事项和未验证缺口。

2. **Show, don't just tell**  
   设计、architecture、UI、data flow 用真实 case 的图形例子：before/after、真实运行产物、Mermaid/diagram，或同一 case 上的 side-by-side 多方案对比。

3. **Shift Left on repeated corrections**  
   同一类错误被 human 抓住超过一次时，先做成可执行检查（test、type、lint、hook）。无法自动化时才退回一条短规则。

## Skills

| Skill | 何时触发 |
|:------|:---------|
| [`ai-output-review`](skills/ai-output-review/SKILL.md) | 把 AI 生成的 idea、plan、code change 或 deliverable 交给 human review |
| [`brainstorm`](skills/brainstorm/SKILL.md) | 探索尚未定型的 idea 或 design option，需要比较真实 alternatives |
| [`verify-evidence`](skills/verify-evidence/SKILL.md) | 核验 claimed behavior、test 结果或完成声明是否成立 |
| [`shift-left`](skills/shift-left/SKILL.md) | human 纠正、驳回，或指出重复错误 |
| [`skill-creator`](skills/skill-creator/SKILL.md) | 创建、更新、合并、拆分或验证 project-local Skill |
