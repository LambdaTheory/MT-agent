---
type: architecture
title: 运行时与模块边界
description: 从飞书进程入口进入工具注册表、LLM planner、确认卡和中央执行器，说明新增能力应落在哪一层以及哪些工具绝不能被 planner 直接选中。
tags: [runtime, planner, tool-registry, confirmation, boundaries]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-19T17:52:54.740Z
sources:
  - id: openwiki-source-573045ebdb6009ccb0012e33
    resource: repo://AGENT.md
  - id: openwiki-source-8d6673cbd8606c413ad5ac01
    resource: repo://docs/llm-agent-runtime.md
  - id: openwiki-source-cf582714eefcd2271324b5f8
    resource: repo://src/agentRuntime/approvalCard.ts
  - id: openwiki-source-6f9429486e312c2da26e071c
    resource: repo://src/agentRuntime/planner.ts
  - id: openwiki-source-69c2fa64890d8eb80ed07d05
    resource: repo://src/agentRuntime/toolRegistry.ts
  - id: openwiki-source-8b4e31a6479c68f6a97c23b3
    resource: repo://src/cli/feishuBotSdk.ts
  - id: openwiki-source-3b0d4739e5f4ef77599f494e
    resource: repo://src/feishuBot/agentToolExecutor.ts
generated: { by: "claude-code", at: "2026-12-19T17:52:54.740Z" }
---

# 运行时与模块边界

理解这个仓库的关键不是模块目录，而是「LLM 只做理解与选择，本地代码负责校验与执行」这条分层。任何新功能先判断自己属于只读查询、计划生成、高风险执行还是纯展示，再决定放在哪一层。

## 两个飞书入口，一套运行时

生产主入口是 SDK 长连接 `src/cli/feishuBotSdk.ts`，HTTP callback `src/cli/feishuBot.ts` 保留兼容。两者都在启动时加载 `.env`、构造 LLM provider、审计 logger 和审批白名单，再把 planner 与 explore provider 注入 Bot。[SDK 入口装配](../../src/cli/feishuBotSdk.ts#L28-L52) 生产优先使用 SDK 入口，但涉及卡片回调时必须同时核对 SDK 与 HTTP 两条路径的行为。[模块边界与双入口约定](../../AGENT.md#L288-L296)

## LLM 的职责边界

LLM 通过 OpenAI-compatible `/chat/completions` 接收自然语言，输出「选择一个已注册工具」或「一组带占位符的多步计划」，并抽取结构化参数。数据读取、审批卡生成和真实执行仍由本地代码完成。[运行时总原则](../../docs/llm-agent-runtime.md#L3-L7)

- 商品复制、下架、改价、规格/租期变更等写操作必须经过飞书确认卡。
- 日报生成与仪表盘刷新会触发重抓取，也必须确认。
- 报表重发/推送、关单同步/报告等非商品变更可以直接执行。
- 多步计划在执行到写步骤时暂停；确认后只执行当前步骤，再恢复余下步骤。

## 工具注册表是唯一契约

所有工具都在 `src/agentRuntime/toolRegistry.ts` 中声明 name、description、`risk`、`requiresConfirmation`、`inputSchema`、`resultMetadataSchema` 和 `plannerVisible`。planner 侧只暴露 `plannerVisible !== false` 的工具，且执行前仍按同一份 schema 校验参数。[工具定义示例](../../src/agentRuntime/toolRegistry.ts#L1077-L1100) [planner 可见性过滤](../../src/agentRuntime/planner.ts#L202-L221)

schema、工具元数据、执行端和测试必须同步修改。schema 声明了执行端做不到的字段，或执行端接受了 schema 不允许的参数，都会变成「假能力」。

## 隐藏工具与确认卡

高风险执行工具通常是 `plannerVisible: false` 的隐藏工具，例如失活刷新执行、托管冲突清理执行、批量改价 apply 和单品改价 apply。它们不能被 planner 直接选中，也不能作为 continuation 的后续步骤，只能由已持久化的 plan 或已保存的 requestRef 加确认卡触发。[高风险执行工具定义](../../src/agentRuntime/toolRegistry.ts#L1374-L1410) [隐藏工具的执行入口](../../src/feishuBot/agentToolExecutor.ts#L4113-L4121)

通用确认卡的 `confirmationKey` 是请求内容的 SHA-256 前缀；解析时重新计算并比对，篡改卡片 payload 会直接失败。隐藏工具还要求调用方显式允许 `allowHiddenTool`，并携带有效 key。[确认 key 的生成与校验](../../src/agentRuntime/approvalCard.ts#L149-L173) [确认请求解析](../../src/agentRuntime/approvalCard.ts#L247-L264)

## 中央执行器与演进方向

`executeAgentToolRequest()` 目前是一个约 4300 行的中央 switch，租赁、日报、链接和 operations 逻辑交织在一起。[中央执行器与 switch](../../src/feishuBot/agentToolExecutor.ts#L3714-L3751) 已形成的路线是先做 executor registry 收口，再抽 publicTraffic 只读工具、rental 只读工具，最后才迁移高风险写链路；不建议在现状上直接叠加 AgentTask Kernel。[演进顺序](../../AGENT.md#L36-L46)

Daily Mission 目前只有 collect → plan → approval 骨架，审批一致性、幂等和 artifact 隔离仍有高优先级缺口，在修复和回归完成前不应接入真实运营写操作。[Daily Mission 当前边界](../../AGENT.md#L424-L424)

## 新增能力落在哪一层

| 需求 | 应落位置 | 不要做 |
|---|---|---|
| 新数据查询/聚合 | `src/agentData/` 或领域模块，再暴露只读工具 | 不在 LLM prompt 或飞书 handler 里算数 |
| 新卡片展示 | `src/feishuBot/*Card.ts` 或领域 card builder | 不把展示文本反解析成执行参数 |
| 新高风险写操作 | 领域 plan/execute 模块 + hidden 工具 + 确认卡 + 审计 | 不让 planner 直接构造执行 payload |
| 新外部依赖 | 独立 client/adapter，带超时、错误归一化和 no-real-op 测试替身 | 不在业务逻辑里散落 fetch |
| 新链路编排 | `src/agentRuntime/` 的计划与 continuation | 不用自由文本 reason 推导参数 |
