# 架构决策记录（ADR）

> 采用 [MADR 4](https://adr.github.io/madr/)；文件名 `NNNN-short-title.md`；`0000` 留给「采用 MADR」。

## 本仓库怎么用

MT-agent 是个人名下仓库（`Newoahil/MT-agent`）。按 Mylords ADR-0021 的约定，项目记忆随仓库和 PR 提交，不适用「非个人名下仓库忽略 OpenWiki/ADR」的规则。

- 新决策：复制 `template.md`，从 `0001` 起顺序编号，写入 `docs/adr/`。
- 状态：`proposed` 起稿，维护人确认后改 `accepted`；接受后正文不改，改变决定时新增 ADR，旧 ADR 标 `superseded` 并回链。
- Agent 只能起草 `proposed`，不替维护人拍板。
- 什么算决策：影响架构、对外契约、数据/权限边界、长期约定或不可逆取舍。执行细节不写。
- 逆向补录：以当前代码、README 和已合并行为依据补写的 ADR 仍标 `proposed`，等待维护人确认。

## 与其它文档的分工

| 文件 | 职责 |
|---|---|
| `docs/adr/` | 长期决策：为什么这样定，放弃过什么，后果是什么 |
| `AGENT.md` | 项目记忆与操作手册：模块现状、开发规范、运行、安全、验证 |
| `README.md` | 对外项目总览、安装与常用命令 |
| `docs/superpowers/specs/`、`plans/` | 单次需求的设计规格与实施计划 |
| `docs/delivery/`、`docs/security/` | 交付记录与专项审计 |
| `openwiki/` | 由 OpenWiki 生成的代码证据索引；不手改生成内容 |

`MT-agent` 与 `MT-agent-pi` 是两个独立仓库，各自的 ADR 和 OpenWiki 不合并、不互相复制。

## 索引

| ADR | 标题 | 状态 | 日期 |
|---|---|---|---|
| [0000](0000-adopt-madr.md) | 采用 MADR 4 记录架构决策 | proposed | 2026-12-20 |
| [0001](0001-architecture-boundaries.md) | 确定性执行核心与 LLM 规划边界 | proposed | 2026-12-20 |
| [0002](0002-key-data-flows.md) | 关键数据流与持久化契约 | proposed | 2026-12-20 |
| [0003](0003-deployment-and-runtime.md) | 部署与运行基线：单机 PM2 + 本机运行状态 | proposed | 2026-12-20 |
| [0004](0004-external-dependencies.md) | 外部依赖的适配器边界与失败语义 | proposed | 2026-12-20 |
| [0005](0005-docs-and-openwiki-governance.md) | 项目记忆：ADR + OpenWiki 与两仓隔离 | proposed | 2026-12-20 |

## 约定

- 编号一旦使用不回收；删除或废弃通过状态表达。
- 决策正文至少包含 Context、Decision Drivers、Considered Options、Decision Outcome、Consequences 和 More Information。
- 引用代码时写仓库相对路径；引用外部依据时写明确名称，不写本机绝对路径。
