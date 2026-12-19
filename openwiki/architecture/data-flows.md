---
type: architecture
title: 关键数据流与产物
description: 沿公域日报、链接档案与库存快照、租赁改价写入、审计 trace 四条主链路，定位输入、计算层、产物位置与失败边界。
tags: [data-flow, public-traffic, link-registry, rental, audit]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-19T17:52:54.740Z
sources:
  - id: openwiki-source-573045ebdb6009ccb0012e33
    resource: repo://AGENT.md
  - id: openwiki-source-f5a18fb99d27034c46bda53c
    resource: repo://src/audit/auditLogger.ts
  - id: openwiki-source-5e79d9418a030e8f45deefb4
    resource: repo://src/audit/config.ts
  - id: openwiki-source-28224aee5503f8c65c465557
    resource: repo://src/audit/storage.ts
  - id: openwiki-source-2b3cf9c398b2a8f97bfbf717
    resource: repo://src/cli/publicTrafficReport.ts
  - id: openwiki-source-080e929a85d51b0f84e14d25
    resource: repo://src/feishuBot/rentalPrice.ts
  - id: openwiki-source-937da7153bc1bd34b0dcd5b6
    resource: repo://src/inventoryStatus/snapshot.ts
  - id: openwiki-source-63c7bcbb3dfbf65e57f3b196
    resource: repo://src/inventoryStatus/store.ts
  - id: openwiki-source-e81055df166057784a979ef9
    resource: repo://src/linkRegistry/buildRegistry.ts
  - id: openwiki-source-e540173703ea5621e4e14ce2
    resource: repo://src/publicTraffic/analyzePublicTrafficData.ts
  - id: openwiki-source-ed9481e3e3769670995075b9
    resource: repo://src/publicTraffic/paths.ts
generated: { by: "claude-code", at: "2026-12-19T17:52:54.740Z" }
---

# 关键数据流与产物

这个仓库没有一条统一的「请求 → 数据库」主链路，而是四条各自闭合的业务流。改代码前先确认自己落在哪条流里，避免把展示逻辑、业务计算和执行副作用混在一起。

## 一条公域日报从抓取到飞书

`npm run public-traffic-report` 先加载 `.env` 与 `config/agent.config.json`，按运行日期建立 `output/<runDate>/`，然后一次抓取商品总表、公域曝光、1/7/30 日访问页和订单分析。[日报 CLI 的抓取与上下文装配](../../src/cli/publicTrafficReport.ts#L531-L560) 之后还会从商品总表刷新商品 ID 映射、读取 daemon 商品目录快照，并把商品快照合并进生命周期状态。

计算与分析落在 `src/publicTraffic/`：`analyzePublicTrafficData()` 接收已规范化的行、规则配置和概览，输出报告草稿上下文，不自己读文件或发消息。[分析入口](../../src/publicTraffic/analyzePublicTrafficData.ts#L354-L375) 生成的上下文随后被 Markdown、Excel、飞书卡片和库存快照共用。

产物路径集中定义在一个工厂函数里：日报 Markdown/XLSX、上下文 JSON、同款组经营快照和运行状态都按 `output/<runDate>/` 命名，生命周期与 daemon 快照则放在 `output/state/`。[公域日报产物路径](../../src/publicTraffic/paths.ts#L29-L67) 日报末尾会写 `public-traffic-run-state.json`，用于判断是否需要重建或重发，而不是靠目录名猜业务日期。[产物写出与运行状态](../../src/cli/publicTrafficReport.ts#L752-L800)

## 链接档案与库存快照

链接档案不是日报里的一次性字段，而是长期事实源。每条档案在收尾时对多个来源的 `listingState` 观测做仲裁，统一派生粗粒度 `status`；`delisted` 与 `gone` 都会成为 `removed`，因此不会进入改价、补链、规格删除或活动刷新候选。[档案收尾与状态仲裁](../../src/linkRegistry/buildRegistry.ts#L745-L777) daemon 商品目录是单向读入的高可信来源，快照保存在 `output/state/link-registry-daemon-catalog.json`。[状态语义与 daemon 边界](../../AGENT.md#L536-L546)

库存「同款组经营快照」是链接档案与日报行的只读派生：固定 `schemaVersion: 1`、`generationId` 和 `1d/7d/30d` 周期，`null` 表示来源不可用，必须与真实零值区分。[快照构建](../../src/inventoryStatus/snapshot.ts#L213-L220) 读取侧必须走严格 reader；缺文件、截断 JSON、旧/未来 schema 或结构非法都会返回 `null`，调用方不得用浅层 `JSON.parse` 绕过。[严格读取契约](../../src/inventoryStatus/store.ts#L108-L144)

## 租赁改价的写入闭环

租赁改价是仓库里副作用最强的链路。预览阶段先通过 daemon 读取 SaaS 商品详情页当前值，生成 diff、审计任务和回滚文件；审计发现错误时，执行阶段会直接拒绝，不进入 apply。[改价预览](../../src/feishuBot/rentalPrice.ts#L2071-L2100) [执行前的审计门禁](../../src/feishuBot/rentalPrice.ts#L2105-L2175)

确认后的真实执行按 `apply → submit → readback verify` 串行推进，submit 必须携带 `expectedProductId` 校验当前商品页；readback 只认结构化的期望字段，不反解析自由文本。分片计划在每个 chunk 成功后还会对整个商品再回读一次，交叉校验所有规格字段，避免后一个 chunk 的保存覆盖前一个 chunk 的写入。[分片汇总的整品回读](../../src/feishuBot/rentalPrice.ts#L2295-L2330) [单次执行的 apply/submit/verify](../../src/feishuBot/rentalPrice.ts#L2417-L2548)

## Audit Logger 的可回放 trace

集中审计只覆盖显式选定的 11 个 Bot 工具，包括日报查询、商品/链接查询、日报重发/推送、日报生成和仪表盘刷新；它不代表所有 CLI 或所有工具都已接入。[审计工具白名单](../../src/audit/config.ts#L5-L19)

本地产物按日切分：`audit-<date>.jsonl` 保存原始事件，`retry-queue.jsonl` 保存可重试的远程投递失败，`isolate-<date>.jsonl` 保存不可重试或坏记录，`replay.lease` 提供回放互斥。[审计存储路径](../../src/audit/storage.ts#L118-L132) 一条规范 trace 覆盖 `run.start → agent.start → tool.start → tool.end/tool.error → agent.end → run.final_result`，工具 span 的起止由 logger 的 `start/end/error` 写入。[工具 span 写入](../../src/audit/auditLogger.ts#L218-L262) [trace 顺序与关闭时序](../../AGENT.md#L492-L506)

## 失败时先看哪一层

- 日报缺数据：先看抓取层的 `collection.complete` 与原始 JSON，再看分析规则；不要把空表直接当成功。
- 库存卡查不到：先按严格 reader 的规则检查快照 schema、`generationId` 和业务日期，再怀疑查询层。
- 改价结果可疑：先看 `vendor/.rental-price-agent-data/artifacts/mt-agent-audit` 下的 execution/verify 产物，再决定是否补执行；不要重复确认整批任务。
- 审计断链：先看 `output/audit/` 的 raw、retry、isolate 三类文件，再检查远程 ingest 是否配置了有效 `/v1/ingest` URL。
