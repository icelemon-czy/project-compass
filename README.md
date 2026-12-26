# Project Compass

Project Compass 是一套轻量的 `AGENTS.md` + `skills/` kit，用来让 AI-assisted work 对人可核验：结论绑定 hard evidence，设计用真实 case 展示，重复错误左移成可执行检查。

## Layout

```text
.
├── .gitignore
├── LICENSE
├── README.md
├── AGENTS.md
└── skills/
    ├── ai-output-review/SKILL.md
    ├── brainstorm/SKILL.md
    ├── verify-evidence/SKILL.md
    ├── shift-left/SKILL.md
    └── skill-creator/SKILL.md
```

## Skills

| Skill | 做什么 |
|:------|:-------|
| `ai-output-review` | 交付前给出 Summary + Hard Evidence + Boundaries、图形/具体例子、以及 1–3 个 Review Focus |
| `brainstorm` | 用一个真实 case 把 2–5 个候选方案并排展开，收敛 design direction |
| `verify-evidence` | 沿 Claim → Real check → Assertion → Production path → `PASS`/`BLOCKED` 核验证据 |
| `shift-left` | 把重复纠正变成最小可执行检查，并定期删掉已被代码强制的 prose 规则 |
| `skill-creator` | 创建、更新或精简 `skills/<name>/SKILL.md`，并验证 trigger boundary |

## Usage

把本仓库的 `AGENTS.md` 和 `skills/` 放进目标项目，或让 agent 直接读取它们。工作约定以 `AGENTS.md` 为准，具体流程按上表触发对应 Skill。

## License

[MIT License](LICENSE)
