---
status: proposed
date: 2026-12-20
deciders: []
consulted: []
informed: []
---

# 采用 MADR 4 记录架构决策

## Context and Problem Statement

本仓库已有大量 `docs/superpowers/specs/`、`plans/`、`delivery/` 和审计文档，但它们记录的是某次需求的方案、实施步骤或阶段性结论，不是「以后改代码时要遵守的长期决策」。仓库此前没有 `docs/adr/`，也没有 OpenWiki 证据索引；新接手的 Agent 只能从 `AGENT.md` 和代码反推边界。

MT-agent 是个人名下仓库（`Newoahil/MT-agent`），按 Mylords ADR-0021 的约定，项目记忆应随仓库和 PR 提交，而不是只放在本机或云端。另一个仓库 `MT-agent-pi` 是独立项目，不能把两仓的文档和决策混在一起。

## Decision Drivers

- 决策要跟着仓库走，clone 即可读，能 diff、能 review。
- 只使用 Markdown，不引入服务或运行时依赖。
- 编号稳定；接受后的正文不改，改变决定时新增 ADR 取代旧 ADR。
- Agent 只能起草 `proposed`，由维护人确认后才改为 `accepted`。

## Considered Options

- MADR 4
- Nygard 模板
- 继续使用自由格式的 spec/plan 文档

## Decision Outcome

Chosen option: "MADR 4"，因为它在 Markdown frontmatter 中表达状态、日期、决策者与取舍，正文结构固定，适合人和 Agent 共同维护；`0000` 固定记录格式本身，后续决策从 `0001` 起。

### Consequences

- Good, because 决策与代码同仓，PR 可以同时 review 行为变化和决策依据。
- Good, because 状态、编号和索引有明确规则，不依赖个人记忆。
- Bad, because 需要维护索引和状态；`proposed` 的决策在被确认前不能当作已拍板。
- Bad, because 逆向补录的 ADR 需要维护人逐条确认，不能自动标成 `accepted`。

## More Information

- 模板：`docs/adr/template.md`
- 索引：`docs/adr/README.md`
- 仓库入口：`AGENT.md`
- Mylords ADR-0021「非个人名下的仓库不提交我们生成的项目记忆」：个人名下仓库不适用忽略规则，记忆随 PR 提交。
