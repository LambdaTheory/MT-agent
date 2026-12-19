---
status: proposed
date: 2026-12-20
deciders: []
consulted: []
informed: []
---

# 关键数据流与持久化契约

## Context and Problem Statement

仓库有四条长期运行、互相依赖的数据流：公域流量日报、链接档案与库存快照、租赁改价写入、Audit Logger trace。它们各自产生大量运行产物，但此前没有一份文档集中说明「谁是事实源、产物写到哪里、失败时以什么为准」。新 Agent 容易把日报目录名当业务日期、把空数据当成功、把审计产物当业务状态。

## Decision Drivers

- 日报、链接档案、库存快照和改价审计会被飞书 Bot、CLI 和后续 Agent 共同消费。
- 运行产物在 `output/` 下按日期堆积，必须能追溯业务日期和 generation。
- 写操作失败时必须保留可诊断证据，不能让本地状态掩盖 SaaS 真实状态。
- 审计 trace 需要可回放，且远程投递失败不能改变业务响应。

## Considered Options

- 让每条链路各自定义产物和状态语义。
- 统一规定四条链路的事实源、产物位置、失败语义和日期口径。

## Decision Outcome

Chosen option: "统一规定四条链路的事实源与持久化契约"。

### 1. 公域流量日报

- 输入：商品总表、公域曝光、1/7/30 日访问页、订单分析。
- 计算：`src/publicTraffic/` 的纯分析函数接收已规范化数据，不读文件、不发消息。
- 产物：`output/<runDate>/` 下的 Markdown、XLSX、上下文 JSON、库存快照和运行状态；生命周期与 daemon 快照写入 `output/state/`。
- 日期口径：业务数据日以 `公域数据上下文_<runDate>.json` 的 `date` 为准，`output/<runDate>/` 只是运行目录，不得用目录名推断业务日期。

### 2. 链接档案与库存快照

- 链接档案是长期事实源；`listingState` 由多来源观测仲裁，`delisted` 与 `gone` 都派生为 `status=removed`，不得进入写操作候选。
- daemon 商品目录是单向读入的高可信来源，快照保存在 `output/state/link-registry-daemon-catalog.json`；MT-agent 不把本地状态回写到 daemon。
- 同款组经营快照固定 `schemaVersion: 1`、`generationId` 和 `1d/7d/30d` 周期；`null` 表示来源不可用，必须与真实零值区分。
- 快照读取必须走严格 reader；非法结构返回 `null`，调用方不得用浅层 `JSON.parse` 绕过。

### 3. 租赁改价写入

- 预览阶段通过 daemon 读取 SaaS 商品详情页当前值，生成 diff、审计任务和回滚文件。
- 执行阶段先校验审计完整性；审计错误或文件缺失时直接拒绝，不进入 apply。
- 执行顺序固定为 `apply → submit → readback verify`；submit 必须携带 `expectedProductId`。
- 分片计划在每个 chunk 成功后还会整品回读交叉校验，避免后一个 chunk 覆盖前一个 chunk 的字段。
- 失败必须保留 execution/verify 产物到 `vendor/.rental-price-agent-data/artifacts/mt-agent-audit`，不能只返回文本错误。

### 4. Audit Logger

- 只覆盖显式选定的 11 个 Bot 工具，不代表所有 CLI 和工具都已接入。
- 本地产物为按日 `audit-<date>.jsonl`、`retry-queue.jsonl`、`isolate-<date>.jsonl` 和 `replay.lease`。
- trace 覆盖 `run.start → agent.start → tool.start → tool.end/tool.error → agent.end → run.final_result`。
- 远程投递失败只进入重试或隔离，不改变业务响应；关闭时序必须满足 `ingest 750ms < flush 1500ms < PM2 kill_timeout 3000ms`。

### Consequences

- Good, because 四条链路的事实源、产物和失败语义有统一入口，排查时不需要重新猜。
- Good, because 日期、generation 和审计证据可以逐条核对，避免「空数据当成功」。
- Bad, because 产物结构变更需要同时更新读取方、严格 reader 和回归测试。
- Bad, because `output/` 是本机运行状态，换机器或清理输出后，部分历史只能依赖源数据重建。

## More Information

- `AGENT.md` 4.3、4.7、4.8、4.11 节与 6 节
- `src/cli/publicTrafficReport.ts`
- `src/publicTraffic/paths.ts`
- `src/linkRegistry/buildRegistry.ts`
- `src/inventoryStatus/snapshot.ts`、`src/inventoryStatus/store.ts`
- `src/feishuBot/rentalPrice.ts`
- `src/audit/config.ts`、`src/audit/storage.ts`
- `openwiki/architecture/data-flows.md`
