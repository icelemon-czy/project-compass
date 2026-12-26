---
name: verify-evidence
description: "独立核验 claimed behavior 或完成声明是否被真实检查、具体 assertion 和生产调用链支撑。Use when verifying tests, claimed fixes, completion reports, or review evidence; not for ordinary implementation, product brainstorming, or trusting a green summary as proof."
---

# Verify Evidence

核验一条 claim 是否成立。绿色 test summary、traceability 标签和 agent self-report 都不是 proof。范围内每条 claimed behavior/requirement 必须走完整证据链，结论只有 `PASS` 或 `BLOCKED`。

## Boundary

- 触发：需要确认实现、修复、测试或完成声明是否真实成立。
- 不触发：尚未形成可核验 claim 的探索；或只需解释现有代码事实。
- 默认只读核验并返回 verdict。用户明确要求修复时，再改代码并重新走本流程。

## Chain

对范围内每条 claim 建立一行证据：

`Claim → Real test/check → Concrete assertion → Production call path → Verdict`

| Claim | Real check | Concrete assertion | Production call path | Anti-pattern | Verdict |
|:------|:-----------|:-------------------|:---------------------|:-------------|:--------|

每行必须确认：

1. 实际运行了最小相关 test/check，并保留 command、exit code、关键 output。
2. Assertion 对准 claim 的可观察结果。仅 truthy、defined、non-null 或自比较属于弱断言。
3. 检查真实触发了 claim 的前置条件，并走到生产入口。Mock 外部依赖可以，mock 被测主体不可以。
4. 删除或破坏关键实现后，该检查应当失败；否则可能是 false pass。
5. 关键 error、boundary、permission、compatibility 路径若被声称覆盖，必须有对应检查。

## Anti-patterns to audit

逐项排查，命中即记入 findings：

- 弱断言或错位 assertion
- mock 被测主体
- `.only`、无理由 skip/pending、吞异常、空 snapshot、条件永真
- skipped tests 被算进通过
- false pass：检查不会因实现损坏而失败
- 生产路径未被触达
- 用过期、局部或不可复现的结果宣称完成

## Verdict

- `PASS`：范围内每条 claim 都有完整证据链，且无阻塞反模式。
- `BLOCKED`：任一 claim 缺检查/证据，或命中弱断言、mock 被测主体、异常跳过、失败检查、生产路径未触达、false pass、关键证据缺失。

不设置“有警告也自动通过”的中间态。非阻塞观察项单独记录，不能掩盖 blocking finding。

## Output

报告：

- Scope
- 实际运行的 command、exit code、关键 output
- 打开检查过的 file 与 `file:line`
- 逐条 claim 的证据链
- Anti-pattern findings
- **Boundaries, Assumptions & Unverified**
- Verdict：`PASS` 或 `BLOCKED`

不要把绿色摘要或未打开核对的 self-report 写成 proof。

## Anti-patterns

- 把 test runner 的绿色 summary 当成完成证明。
- 只看测试文件名或 coverage 数字，不打开 assertion 和生产调用链。
- 为了得到 `PASS` 而弱化、跳过或改写正确检查。
- 隐瞒未运行、未打开或无法复现的缺口。
