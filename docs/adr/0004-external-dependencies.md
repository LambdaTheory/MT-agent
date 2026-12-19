---
status: proposed
date: 2026-12-20
deciders: []
consulted: []
informed: []
---

# 外部依赖的适配器边界与失败语义

## Context and Problem Statement

MT-agent 的事实数据全部来自外部系统：飞书、OpenAI-compatible LLM、租赁 SaaS daemon、支付宝业务后台、goods-manager、关单备注 API、价格监控 API 和 Audit ingest 服务。这些依赖的可用性、版本和鉴权方式各不相同。如果业务模块直接散落 `fetch` 或默认「失败即空」，会把外部故障伪装成业务结论。

## Decision Drivers

- 外部依赖不可控，必须区分「没有数据」「没有权限」「服务不可用」和「本地逻辑错误」。
- 租赁 daemon 有协议版本和状态协商，不能静默降级。
- 凭据不能进入仓库、日志、卡片或测试断言。
- 单元测试不能依赖真实外部服务。

## Considered Options

- 每个模块直接调用外部接口，失败时返回空值。
- 为每个外部系统建立独立 client/adapter，统一超时、错误归一化和测试替身。

## Decision Outcome

Chosen option: "独立 client/adapter + 明确失败语义"。

依赖边界：

1. **飞书**：通过 tenant access token 调用开放平台消息接口；SDK 长连接与 HTTP callback 双入口共享同一套确认和审计语义。发送失败必须返回 `sent:false` 或记录失败，不伪造成功。
2. **LLM**：可选依赖。`MT_AGENT_LLM_*` 优先于 `LLM_*`；缺 base URL 或 model 时禁用 planner；`MT_AGENT_LLM_PROVIDER=disabled` 可显式关闭。planner 不可用不影响确定性命令。
3. **rental-price-agent daemon**：vendored release，默认 `127.0.0.1:9223`；每次非 ping/hello 命令先做 `hello` 协商，mutation 要求 `persistedStateReady`。连接失败返回「daemon 不可达」，版本或状态不兼容直接拒绝。
4. **支付宝业务后台**：Playwright + 可复用浏览器 profile；登录态分为 `dashboard-ready`、`select-identity`、`login-page`、`loading-or-unknown`，必须区分空数据、登录失效和选择器失效。
5. **goods-manager**：可选只读；未配置或读取失败返回空新品池，不阻断日报。
6. **关单备注 API**：三个环境变量齐全才创建 provider；请求失败向上抛出，由调用方决定是否降级。
7. **价格监控 API**：可选只读；读取失败回退本地 market-price 数据。
8. **Audit ingest**：只接受绝对 `http(s)://.../v1/ingest`；URL 非法时启动失败；投递失败进入 retry queue 或 isolate，不改变业务响应。
9. 所有凭据只放在本机 `.env` 或 daemon sibling data root；仓库只提交 `.env.example`。

### Consequences

- Good, because 外部故障有明确语义，不会被静默转换为「没有数据」。
- Good, because 测试可以用 fake provider 和 fixtures，不需要真实网络。
- Bad, because 每个依赖都需要维护 adapter、超时、错误映射和版本兼容，代码量增加。
- Bad, because 真实外部契约变化仍需人工核对，单测通过不代表线上可用。

## More Information

- `AGENT.md` 4.2、4.10、4.13、8 节
- `src/notify/feishuApp.ts`
- `src/llm/openAiCompatibleProvider.ts`
- `src/feishuBot/rentalPrice.ts`
- `src/crawler/loginState.ts`
- `src/publicTraffic/goodsManagerNewProducts.ts`
- `src/closedOrderFeedback/apiProvider.ts`
- `src/agentRuntime/marketPriceApiClient.ts`
- `src/audit/http.ts`
- `openwiki/integrations/external-dependencies.md`
