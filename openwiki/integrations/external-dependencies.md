---
type: integration
title: 外部依赖与契约
description: 列出飞书、LLM、租赁 daemon、业务后台抓取、goods-manager、关单备注、价格监控和审计 ingest 的接口边界、失败语义与凭据规则。
tags: [integrations, feishu, llm, rental-daemon, external-api, secrets]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-19T17:52:54.740Z
sources:
  - id: openwiki-source-5f5b95b3d6a215fa02ceb945
    resource: repo://.env.example
  - id: openwiki-source-ea70eb6c045047448e446296
    resource: repo://.gitignore
  - id: openwiki-source-c84e64a091f2435b3305442c
    resource: repo://config/agent.config.json
  - id: openwiki-source-54cf4df5f6101f1d1e93728a
    resource: repo://src/agentRuntime/marketPriceApiClient.ts
  - id: openwiki-source-2d76c2d91849e34aba3b8ef9
    resource: repo://src/agentRuntime/marketPriceCollector.ts
  - id: openwiki-source-fc3838e4429b82cd0e155b83
    resource: repo://src/audit/http.ts
  - id: openwiki-source-2b3cf9c398b2a8f97bfbf717
    resource: repo://src/cli/publicTrafficReport.ts
  - id: openwiki-source-eae2e12d078876260cee0e31
    resource: repo://src/closedOrderFeedback/apiProvider.ts
  - id: openwiki-source-07148ea66555a1b20b1411f4
    resource: repo://src/crawler/loginState.ts
  - id: openwiki-source-080e929a85d51b0f84e14d25
    resource: repo://src/feishuBot/rentalPrice.ts
  - id: openwiki-source-c7a516b5fb7145c6002707b3
    resource: repo://src/feishuBot/sdkClient.ts
  - id: openwiki-source-f9ec5556653630dcd4174107
    resource: repo://src/llm/openAiCompatibleProvider.ts
  - id: openwiki-source-780dca9a38985b961bbce69b
    resource: repo://src/notify/feishuApp.ts
  - id: openwiki-source-c1c70474e4bace6d352b3f7a
    resource: repo://src/publicTraffic/goodsManagerNewProducts.ts
  - id: openwiki-source-4fbb7bd4fc0c4ece815088bc
    resource: repo://vendor/rental-price-agent/package.json
  - id: openwiki-source-9d07f46511952a4717f7db05
    resource: repo://vendor/rental-price-agent/release-manifest.json
generated: { by: "claude-code", at: "2026-12-19T17:52:54.740Z" }
---

# 外部依赖与契约

MT-agent 自己不产生业务数据，所有事实都来自外部系统。每个外部依赖都应该是独立 client/adapter，带超时、错误归一化和可替换的测试替身；业务模块不直接散落 `fetch`。

## 依赖总表

| 依赖 | 方向 | 必需性 | 失败时的行为 |
|---|---|---|---|
| 飞书开放平台 | 读写 | Bot/日报投递必需 | 发送失败记录日志或返回 `sent:false`，不伪造成功 |
| OpenAI-compatible LLM | 读 | 可选 | provider 缺失/disabled 时 planner 关闭，确定性命令仍可用 |
| rental-price-agent daemon | 读写 | 租赁功能必需 | 不可达或版本不兼容时明确报错，不降级为假执行 |
| 支付宝业务后台（Playwright） | 读 | 抓取类功能必需 | 登录失效、选择器失效、空数据要区分，不在日志泄露凭据 |
| goods-manager API | 读 | 可选 | 未配置或读取失败时返回空新品池，不阻断日报 |
| 关单备注 API | 读 | 可选 | 三个环境变量缺一即不创建 provider |
| 价格监控 API | 读 | 可选 | 读取失败回退本地 market-price 数据 |
| Audit ingest 服务 | 写 | 可选 | 失败进入 retry queue 或 isolate，不改变业务响应 |

## 飞书：交付与控制面

飞书应用通过 `tenant_access_token` 调用开放平台 `im/v1/messages` 发送文本、卡片和图片；HTTP 回调与 SDK 长连接都需要 App ID/Secret。[飞书 token 与消息接口](../../src/notify/feishuApp.ts#L22-L48) 生产 Bot 走 `@larksuiteoapi/node-sdk` 的 `WSClient` 长连接。[SDK 客户端](../../src/feishuBot/sdkClient.ts#L1-L1) [长连接启动](../../src/feishuBot/sdkClient.ts#L555-L556)

飞书既是日报投递通道，也是高风险操作的审批媒介。审批白名单通过 `MT_AGENT_INACTIVE_REFRESH_APPROVER_IDS` 与 `MT_AGENT_CUSTODY_CLEANUP_APPROVER_IDS` 配置，留空时 fail closed，任何人都不能审批。[回调、审批与 LLM 配置样例](../../.env.example#L14-L30)

## LLM：可选的理解层

LLM 通过任意 OpenAI-compatible `/chat/completions` 端点接入，`MT_AGENT_LLM_*` 优先于 `LLM_*`。缺少 base URL 或 model 时 provider 自动禁用；`MT_AGENT_LLM_PROVIDER=disabled` 可显式关闭 planner。[provider 环境判定](../../src/llm/openAiCompatibleProvider.ts#L56-L104) [chat completions 路径](../../src/llm/openAiCompatibleProvider.ts#L103-L105)

planner 不可用不代表 Bot 不可用：确定性命令和只读工具仍可运行。反过来，LLM 可用也不代表可以跳过 schema、确认卡和 hidden-tool 边界。

## rental-price-agent daemon：强版本协商

租赁技能以 vendored 模块随仓库提供，daemon 默认监听 `127.0.0.1:9223`。daemon URL/token 可以用 `RENTAL_PRICE_AGENT_DAEMON_URL` / `RENTAL_PRICE_AGENT_DAEMON_TOKEN` 覆盖，否则从 stable sibling data root（`daemon/daemon.port`、`daemon/daemon.token`）或 legacy 文件读取。[daemon 配置解析](../../src/feishuBot/rentalPrice.ts#L1748-L1767)

每次非 ping/hello 命令都先发 `hello` 做协商；mutation 类命令要求 `persistedStateReady`，否则直接拒绝。请求携带 `x-rental-agent-token`，连接失败归一化为「daemon 不可达」。[hello 协商与命令发送](../../src/feishuBot/rentalPrice.ts#L1769-L1807)

vendored release 的 `package.json.version`、`skillVersion`、`daemonVersion`、`protocolVersion`、`configSchemaVersion`、`stateSchemaVersion` 都是 `1.0.0`，Playwright 固定 `1.60.0`。[vendored release 版本](../../vendor/rental-price-agent/package.json#L1-L20) [release manifest](../../vendor/rental-price-agent/release-manifest.json#L1-L25)

## 业务后台与抓取登录态

抓取依赖 Playwright 和可复用的浏览器 profile；`config/agent.config.json` 指定后台 URL、分页大小和 `browserProfileDir`。[主配置](../../config/agent.config.json#L1-L10) 登录状态分为 `dashboard-ready`、`select-identity`、`login-page`、`loading-or-unknown`，必须区分「页面没数据」和「登录失效/选择器失效」。[登录态分类](../../src/crawler/loginState.ts#L1-L46)

## 其余可选 API

- **goods-manager**：配置 `GOODS_MANAGER_BASE_URL` 后读取 `/api/goods` 最近 7 天新品池；未配置直接返回空，读取失败只记日志，不阻断日报。[新品池读取边界](../../src/cli/publicTrafficReport.ts#L346-L358) [goods 接口路径](../../src/publicTraffic/goodsManagerNewProducts.ts#L44-L57)
- **关单备注**：需要 `CLOSED_ORDER_REMARKS_BASE_URL`、`CLOSED_ORDER_REMARKS_API_TOKEN`、`CLOSED_ORDER_REMARKS_SOURCE_APP_CODE` 三者齐全；请求 `/api/platform/closed-order-remarks/recent`，Bearer token 鉴权。[关单 API provider](../../src/closedOrderFeedback/apiProvider.ts#L62-L101)
- **价格监控**：配置 `MT_AGENT_PRICE_MONITOR_BASE_URL` 后读取 `/api/latest/pricing`，失败回退本地数据。[价格接口](../../src/agentRuntime/marketPriceApiClient.ts#L143-L148) [价格采集配置](../../src/agentRuntime/marketPriceCollector.ts#L30-L36)
- **Audit ingest**：只接受绝对 `http(s)://.../v1/ingest`，不接受 query、fragment 或内嵌凭据；URL 非法时启动失败。[ingest URL 校验](../../src/audit/http.ts#L120-L135)

## 凭据规则

`.env` 与 `.env.*` 被 git 忽略，只提交 `.env.example`；租赁技能的 `.env` 也被单独忽略。[忽略规则](../../.gitignore#L19-L22) 不得在日志、异常、卡片、测试断言或 OpenWiki/ADR 中写入 API key、token、浏览器 profile、真实商户数据。调试真实外部服务前需要明确授权，单测优先使用 fake provider 和 fixtures。
