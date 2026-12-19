---
status: proposed
date: 2026-12-20
deciders: []
consulted: []
informed: []
---

# 项目记忆：ADR + OpenWiki 与两仓隔离

## Context and Problem Statement

MT-agent 与 MT-agent-pi 是两个独立仓库，但都涉及 MT-agent 的业务概念，容易在文档层面被合并成一份。与此同时，仓库已有 `AGENT.md`、`README.md` 和大量 spec/plan/delivery 文档，却没有 ADR 和 OpenWiki 证据索引。新 Agent 要么重复阅读全部历史文档，要么只凭代码猜测边界。

按 Mylords ADR-0021「非个人名下的仓库不提交我们生成的项目记忆」，`Newoahil/MT-agent` 属于个人名下仓库，项目记忆应随仓库和 PR 提交；非个人名下仓库才需要忽略并放到 Mylords 正本。

## Decision Drivers

- 项目记忆必须跟着仓库走，换机器、换 worktree 仍可读。
- 文档要可 review、可 diff，不能只存在于会话或本机。
- OpenWiki 页面必须能追溯到当前代码；不能手写后长期漂移。
- MT-agent 与 MT-agent-pi 的文档和决策不能互相污染。
- 文档不得包含 `.env`、token、浏览器 profile 或真实商户敏感数据。

## Considered Options

- 只保留 `AGENT.md` 和自由格式文档。
- 只建 OpenWiki，不写 ADR。
- ADR 记录长期决策，OpenWiki 记录代码证据索引，两者都随仓库提交。

## Decision Outcome

Chosen option: "ADR + OpenWiki，两者都随仓库提交"。

约定：

1. **决策**：影响架构、对外契约、数据/权限边界或不可逆取舍的决定写入 `docs/adr/`；编号 `NNNN-short-title.md`，`0000` 固定为「采用 MADR 4」。Agent 只起草 `proposed`，维护人确认后才改 `accepted`。接受后正文不改，改变决定时新增 ADR 并标 `superseded`。
2. **项目记忆**：`AGENT.md` 是主记忆文件，负责模块现状、开发规范、运行与安全约束；根目录 `AGENTS.md` 承载 OpenWiki 自动维护的入口区块，并指向 `AGENT.md`。两者不互相复制大段内容。
3. **证据索引**：`openwiki/` 是由 OpenWiki 生命周期生成的仓库证据索引，页面通过 Claims 引用当前代码和文档。不得手改 `.claims`、`.run.json`、生成索引或 OpenWiki 管理区块；源码变化后按 OpenWiki 流程更新页面。
4. **两仓隔离**：`MT-agent` 与 `MT-agent-pi` 分别维护自己的 `AGENT.md`、`docs/adr/` 和 `openwiki/`。任何一仓的文档不得声称同时描述两仓，也不得把另一仓的架构、部署或决策复制过来。
5. **安全**：文档、ADR、OpenWiki 页面和 Issue/PR 评论不得写入 `.env`、API key、token、浏览器 profile、真实商户数据或可复用的凭据路径。
6. **变更范围**：文档治理工单只改文档和知识库文件，不改业务代码；PR 必须写明变更范围与验证方式。

### Consequences

- Good, because 决策和代码证据都在仓库里，PR 可以同时 review 行为和文档。
- Good, because 新 Agent 可以先读 `AGENT.md`、ADR 索引和 OpenWiki quickstart，再按需深入模块。
- Bad, because OpenWiki 页面需要随源码变化维护，否则 Claims 会 stale。
- Bad, because ADR 与 `AGENT.md` 存在内容重叠风险，需要坚持「ADR 记录决策，AGENT.md 记录现状与操作」的分工。

## More Information

- Mylords ADR-0021「非个人名下的仓库不提交我们生成的项目记忆」
- `docs/adr/README.md`
- `AGENT.md` 9 节「必读文档索引」
- `AGENTS.md` 的 OpenWiki 入口区块
- `openwiki/quickstart.md`
- OpenWiki 维护约定：`openwiki/INSTRUCTIONS.md`（由 OpenWiki 生成）
