---
type: quickstart
title: MT-agent 项目入口与边界
description: 用一页回答 MT-agent 是什么、不是什么、主要能力、文档与决策入口、验证命令，以及 MT-agent 与 MT-agent-pi 的两仓边界。
tags: [overview, quickstart, boundaries, documentation]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-19T18:25:30.771Z
sources:
  - id: openwiki-source-573045ebdb6009ccb0012e33
    resource: repo://AGENT.md
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-5cb86fc3e25a4242446811b3
    resource: repo://docs/adr/0005-docs-and-openwiki-governance.md
  - id: openwiki-source-ad966d6b0a022a609a8c370f
    resource: repo://docs/adr/README.md
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
generated: { by: "claude-code", at: "2026-12-19T18:25:30.771Z" }
---

# MT-agent 项目入口与边界

MT-agent 是服务于支付宝商品运营场景的 `Node.js + TypeScript` 自动化项目，当前定位是「以数据分析、报表、提醒、只读查询和人工确认后的半自动执行为主」的运营 Agent 基座。[项目定位](../AGENT.md#L21-L30) [对外总览](../README.md#L1-L5)

它**不是**无人值守的全自动改价、下架、复制商品或上链执行器。LLM 只负责理解自然语言、选择受控工具、抽取结构化参数和形成计划；数据读取、参数校验、业务计算、确认卡、执行和审计由本地 TypeScript 代码完成。[能力与边界](../README.md#L9-L21)

## 先读什么

| 目标 | 入口 |
|---|---|
| 项目记忆、模块现状、开发与安全规则 | [`AGENT.md`](../AGENT.md) |
| 长期架构决策 | [`docs/adr/README.md`](../docs/adr/README.md) |
| 代码证据索引 | 本页与 `openwiki/` 下的页面 |
| 开发前 worktree 规则 | [`docs/worktree-governance.md`](../docs/worktree-governance.md) |
| 安装、配置、常用命令 | [`README.md`](../README.md) |
| 对外交付与运行说明 | [`docs/delivery/`](../docs/delivery/) |

`AGENT.md` 的 9 节维护必读文档索引。[文档索引](../AGENT.md#L891-L911) 阶段性审计文档只代表当时状态；当前实现以代码、测试和 `AGENT.md` 为准。[文档优先级](../AGENT.md#L5-L5)

## 按任务导航

- **改运行时、工具或确认卡**：先读[运行时与模块边界](architecture/runtime.md)。记住 `plannerVisible: false` 的工具不能由 planner 直接选中。[工具契约](../src/agentRuntime/toolRegistry.ts#L1077-L1100)
- **改日报、链接档案、库存快照或改价**：先读[关键数据流与产物](architecture/data-flows.md)。日报业务日期以 `公域数据上下文_<runDate>.json` 的 `date` 为准，不看目录名。
- **部署、重启或排查 `/health`**：读[部署、运行与健康检查](operations/deployment.md)。PM2 两个进程、环境变量和审计关闭时序都在那里。
- **接入或排查外部系统**：读[外部依赖与契约](integrations/external-dependencies.md)。飞书、LLM、租赁 daemon、业务后台和可选 API 的失败语义各不相同。
- **准备提交前的验证**：读[构建、测试与验收](operations/verification.md)。至少跑 `npm run build` 和 `npx vitest run --dir tests`，再按模块补聚焦测试。[基础命令](../AGENT.md#L802-L813)

## 决策记录

`docs/adr/` 采用 MADR 4。当前逆向补录的最小决策集覆盖：架构边界、关键数据流、部署与运行、外部依赖、文档与 OpenWiki 治理，全部为 `proposed`，等待维护人确认。[ADR 索引](../docs/adr/README.md#L28-L37)

Agent 只起草 `proposed`，不替维护人拍板；接受后正文不改，改变决定时新增 ADR 并回链。

## 两个仓库，不要合并

`MT-agent` 与 `MT-agent-pi` 是两个独立仓库，分别维护自己的 `AGENT.md`、`docs/adr/` 和 `openwiki/`。任何一仓的文档不得声称同时描述两仓，也不得把另一仓的架构、部署或决策复制过来。[两仓隔离决策](../docs/adr/0005-docs-and-openwiki-governance.md#L13-L13) [隔离约定](../docs/adr/0005-docs-and-openwiki-governance.md#L40-L40)

## 安全底线

- 对商品/链接有副作用的操作必须经过飞书确认卡，保留 preview → confirmation → execute → verify → audit 路径。
- 真实抓取、PM2 重启、真实消息发送和 daemon 启停都可能产生外部影响，仅在明确授权后执行。
- 文档、Issue、PR、ADR 和 OpenWiki 页面不得写入 `.env`、API key、token、浏览器 profile 或真实商户敏感数据。
- OpenWiki 是生成式证据索引：不手改 `.claims`、`.run.json`、生成索引或 OpenWiki 管理区块。[OpenWiki 使用约定](../AGENTS.md#L13-L22)
