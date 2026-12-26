---
name: shift-left
description: "把 human 纠正或重复出现的错误左移成最小可执行检查。Use when the human corrects the agent, rejects an output, or spots a recurring mistake during review; not for one-off taste comments that cannot recur, or for adding prose rules before trying automation."
---

# Shift Left

human 纠正一次，先修这一次的产物；同一类错误再次出现，就把检查左移到 agent 提交 review 之前。优先可执行检查，prose 规则是最后手段。

## Boundary

- 触发：human 纠正 agent、驳回产出，或在 review 中指出重复错误。
- 不触发：尚未发生的假想风险；或一次性、不可复现的偏好且用户未要求固化。
- 只加能抓住该 failure mode 的最小检查。不要借机重写无关 test、lint 或 `AGENTS.md`。

## Flow

### 1. 定位 root failure mode

写清：这次错在哪一类判断或步骤，为什么现有检查没拦住，同类错误下次会以什么形式再出现。不要只修这一次的表面症状。

### 2. 沿 preference ladder 左移

按这个顺序选择最左且可行的一层：

1. **Type/Schema**
2. **Static Lint/Rule**
3. **Unit/Property/Integration Test**
4. **Hook/CI Check**
5. **Short `AGENTS.md` rule（last resort only）**

能用更左一层抓住，就不要退到更右一层。只有无法自动化时，才加一条短 `AGENTS.md` 规则。

### 3. 实现并验证最小检查

实现那个本应在 human review 前自动抓住这次错误的最小 executable check。必须实际验证：

- 在 bad case 上失败
- 在 good case 上通过

记录 command、exit code 和关键 output。检查本身也要走 [`verify-evidence`](../verify-evidence/SKILL.md)：弱断言或未触达生产路径的 test 不算左移成功。

### 4. 定期 prune

当某条 prose 规则已被 type、lint、test、hook 或 CI 强制后，删掉重复的 prose，避免 `AGENTS.md` 和 Skill 继续膨胀。

## Output

报告：root failure mode、选中的 ladder 层级及为何不能更左、新增或更新的检查、bad/good case 的验证证据、删除的冗余 prose、仍无法自动化的缺口。

## Anti-patterns

- 只道歉或只改这一次产物，不留下能抓住同类错误的检查。
- 一上来就加长篇 `AGENTS.md` 规则，跳过可执行检查。
- 新增检查却不验证它在 bad case 上失败、在 good case 上通过。
- 检查已经生效后，仍保留重复的 prose 规则。
