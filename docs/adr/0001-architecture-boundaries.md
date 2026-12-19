---
status: proposed
date: 2026-12-20
deciders: []
consulted: []
informed: []
---

# 确定性执行核心与 LLM 规划边界

## Context and Problem Statement

MT-agent 通过飞书接受自然语言请求，并具备复制、下架、改价、规格/租期变更等真实商品写操作。LLM 擅长理解模糊表达和选择工具，但它的输出不能直接成为执行参数，也不能拥有权限、确认或回滚的判断权。

仓库当前的实现已经把 LLM 限定为「选工具、提参数、组计划」：`src/agentRuntime/toolRegistry.ts` 定义工具契约，`src/agentRuntime/planner.ts` 只暴露 `plannerVisible !== false` 的工具，真正执行落在 `src/feishuBot/agentToolExecutor.ts` 和领域模块。但这个边界此前只散落在 `AGENT.md` 与代码中，没有一条正式决策记录。

## Decision Drivers

- 商品写操作有真实业务副作用，错误不可轻易撤销。
- LLM 输出可能被 prompt injection、历史提示或歧义污染。
- 工具 schema、执行端和测试必须保持同一份契约。
- 高风险执行需要可审计、可回放、可人工兜底。

## Considered Options

- 让 LLM 直接编排并调用执行接口。
- LLM 只做理解与选择，本地确定性代码负责校验、确认、执行和验证。
- 用第三方 Agent 框架（OpenAI Agents SDK、LangGraph 等）接管运行时。

## Decision Outcome

Chosen option: "LLM 只做理解与选择，本地确定性代码负责执行"，因为工具授权、确认状态机、高风险执行、任务持久化、readback verifier 和业务审计必须由本地代码掌控。

具体边界：

1. LLM 通过 OpenAI-compatible `/chat/completions` 输出单个工具调用或带占位符的多步计划；参数抽取结果仍要经过工具 schema 校验。
2. 工具契约集中在 `src/agentRuntime/toolRegistry.ts`，声明 `risk`、`requiresConfirmation`、`inputSchema`、`resultMetadataSchema` 和 `plannerVisible`。
3. 商品复制、下架、改价、规格/租期变更必须经过飞书确认卡；日报生成与仪表盘刷新也必须确认；报表重发/推送、关单同步/报告等非商品变更可直接执行。
4. 高风险执行工具是 `plannerVisible: false` 的隐藏工具，只能由已持久化的 plan 或 requestRef 加有效 `confirmationKey` 触发，不能作为 continuation 的后续步骤。
5. 新能力优先下沉到 `src/agentData/` 或领域模块，CLI 和飞书 handler 只做参数与展示，不复制业务计算。
6. 第一阶段不使用第三方 Agent 框架接管 tool permission、confirmation、mutation dispatch 或 verifier；OpenAI-compatible SDK 只作为 LLM 客户端、structured output 或 trace adapter。

### Consequences

- Good, because 即使 LLM 输出被污染，也必须通过 schema、确认卡和 hidden-tool 边界才能产生副作用。
- Good, because 工具契约、执行端和测试可以逐项对齐，失败路径可测。
- Bad, because 每个新能力都要同时维护 schema、执行端、确认卡、测试和文档，开发成本高于「让模型自由发挥」。
- Bad, because `src/feishuBot/agentToolExecutor.ts` 目前是巨型 switch，新增工具会继续放大耦合；已规划的 executor registry 收口尚未完成。

## More Information

- `AGENT.md` 4.5、4.6 节与 5.3 节
- `docs/llm-agent-runtime.md`
- `src/agentRuntime/toolRegistry.ts`
- `src/agentRuntime/planner.ts`
- `src/agentRuntime/approvalCard.ts`
- `src/feishuBot/agentToolExecutor.ts`
- `openwiki/architecture/runtime.md`
