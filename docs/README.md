# docs 索引与文档约定

> 本文件只做索引、状态说明和项目记忆归属指引，不记录决策正文，也不替代 `AGENT.md`。
>
> 本仓库是 `LambdaTheory/MT-agent`（组织仓，非个人仓）。按 Mylords ADR-0021，我们生成的 OpenWiki 与 ADR 不提交进本仓库；正本放 Mylords `context/projects/mt-agent/`（`decisions/` + `wiki/`）。

## 1. 文档分层

| 位置 | 放什么 | 状态 |
|---|---|---|
| [`README.md`](../README.md) | 对外项目总览、安装、环境配置、常用命令 | 现行 |
| [`AGENT.md`](../AGENT.md) | 项目记忆与操作手册：模块现状、开发规范、运行、安全、验证 | 现行；最后核对基线 2026-07-22 |
| `docs/worktree-governance.md` | 2026-06-22 的 worktree 现场盘点与开发规程 | **历史快照**；现行强制规则见 `AGENT.md` §5.1；节点任务 worktree 以派发工单和 Mylords 约定为准 |
| `docs/superpowers/specs/` | 单次需求的设计规格 | 历史/按需 |
| `docs/superpowers/plans/` | 分阶段实施计划（TDD 勾选） | 历史/按需 |
| [`docs/delivery/`](delivery/) | 功能交付记录 | 历史 |
| [`docs/security/`](security/) | 专项安全审计 | 历史 |
| `docs/llm-agent-runtime.md`、`docs/agent-command-corpus-template.md`、`docs/cards-previewer.md` 等 | 运行时、语料、卡片预览、交接等专题说明 | 现行/按需 |
| [`TODO.md`](../TODO.md) | 早期 backlog | **部分过期**：飞书 Agent 化、飞书投递、商品 ID 映射等 High Priority 项已实现；`action-candidates.json` 等仍未做 |

`docs/rental-skill-diff-report.md` 是约 389 KB 的生成式差异报告，按审计产物使用，不作为日常阅读入口。

## 2. 按任务读什么

| 任务 | 先读 |
|---|---|
| 改 LLM planner / 工具 / 确认卡 | `AGENT.md` §1.1、§4.5–4.7、§5.3；`docs/llm-agent-runtime.md` |
| 改日报、链接档案、库存、租赁改价 | `AGENT.md` §4.3、§4.8、§4.11、§4.13；对应 `docs/superpowers/specs/` |
| 开发前确认 worktree / 合并规则 | `AGENT.md` §5.1（现行）；`docs/worktree-governance.md` 只作历史现场参考 |
| 运行、PM2、健康检查 | `AGENT.md` §2、§6、§7；`docs/audit-logger-integration-development-assessment-2026-07-21.md` 只作历史评估 |
| 了解文档 / ADR / OpenWiki 归属 | 本文件 §3 |

## 3. 项目记忆归属（本仓）

- `LambdaTheory/MT-agent` 是组织仓，不是个人仓。按 Mylords ADR-0021，我们生成的 **OpenWiki 与 ADR 默认不提交进本仓库**；正本放 Mylords `context/projects/mt-agent/`（`decisions/` + `wiki/`）。
- 本仓库**不新建** `docs/adr/`、`openwiki/`、`wiki-dist/`，也不提交 `.github/workflows/openwiki-update.yml`。需要引用决策时，在本索引或 Issue/PR 里放 Mylords 正本的指针，不复制正文。
- 仓库内保留的文档：`README.md`、`AGENT.md`、本索引，以及既有 `docs/superpowers/`、`docs/delivery/`、`docs/security/`。按 ADR-0021「存量不动」，这些历史文档不批量迁移。
- 如果团队开始在仓库里正式使用 OpenWiki / ADR：先停下来核对 Mylords `registry/projects.yaml` 的 `memory` 字段，由维护人标成 `team` 后再遵守团队约定；不要自行判断。
- 根目录 agent 入口当前是 `AGENT.md`（单数）。Mylords 记忆闭环的约定文件名是 `AGENTS.md`；是否改名或增加一行指针，需维护人确认。

## 4. 维护说明

- 新增文档放在既有分层目录里，并在本文件或 `AGENT.md` §9 增加一行索引；不要只建文件不留入口。
- 审计、评估、交接类文档是时间点快照；结论被后续实现覆盖时，在文首标 `状态：历史` 并指向现行文档。
- 计划类文档完成后，勾选 checkbox，或在文首补 `状态：已完成` 并写清 commit / PR / 验收证据。
- 2026-12-20 的 ADR / OpenWiki 治理审计与补齐方案见 `Newoahil/Mylords-tasks#90`；逆向 ADR 与 OpenWiki 页面草稿按 ADR-0021 放 Mylords 正本，不进入本仓库。
