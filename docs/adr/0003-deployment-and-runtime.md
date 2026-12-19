---
status: proposed
date: 2026-12-20
deciders: []
consulted: []
informed: []
---

# 部署与运行基线：单机 PM2 + 本机运行状态

## Context and Problem Statement

MT-agent 当前部署在一台需要业务网络和可复用浏览器登录态的 Windows 主机上，由 PM2 常驻两个进程：飞书 Bot 和租赁价 daemon。它既不是容器化服务，也没有独立数据库；大量业务状态保存在 `output/`、浏览器 profile 和租赁 daemon 的 sibling data root 中。

这种形态决定了升级、重启、备份和故障恢复的方式。此前部署知识散落在 `AGENT.md`、`ecosystem.config.cjs` 和交接文档里，缺少一条正式决策。

## Decision Drivers

- 必须复用真实业务后台的登录态和账号权限，无法用纯无头服务替代。
- 飞书长连接、租赁 daemon 和本地审计都依赖同一台主机。
- 审计关闭需要给 flush 留出时间，不能被杀进程截断。
- 重启、真实消息、真实抓取和写操作都有外部副作用，必须人工授权。

## Considered Options

- 容器化部署，每次重建环境。
- 单机 PM2 + 本机 profile/state。
- 多机分布式部署，拆分 Bot、抓取和 daemon。

## Decision Outcome

Chosen option: "单机 PM2 + 本机运行状态"。

运行基线：

1. Node.js 20+（建议当前 LTS）、TypeScript 5.8、ESM；CLI 由 `tsx` 直接运行，构建产物输出到 `dist/`。
2. PM2 定义两个应用：
   - `mt-feishu-bot`：`src/cli/feishuBotSdk.ts`，`--import tsx`，`kill_timeout: 3000`。
   - `mt-rental-price-agent`：`vendor/rental-price-agent/scripts/playwright-runner.js daemon start --port=9223`。
3. 配置分为 `.env`（飞书、LLM、外部接口、审计）和 `config/agent.config.json`（后台 URL、周期、分页、输出目录、浏览器 profile、映射路径）。
4. `GET /health` 只做浅层只读 readiness：进程、配置、输出目录、最新日报、关键 state 文件、daemon catalog 和租赁 daemon ping；整体 `fail` 返回 503，其余 200。
5. 审计关闭时序保持 `ingest 750ms < flush 1500ms < PM2 kill_timeout 3000ms`。
6. PM2 重启、真实飞书消息、真实抓取、daemon 启停和商品写操作，仅在明确授权后执行；测试通过不等于生产可用。

### Consequences

- Good, because 可以直接复用业务后台登录态、浏览器 profile 和本机 state，成本最低。
- Good, because PM2 提供基本的自动重启和日志落盘，故障定位路径清晰。
- Bad, because 主机故障、profile 丢失或 `output/` 清理会影响运行连续性，需要人工恢复。
- Bad, because 没有容器隔离，Node 版本、全局依赖和系统环境变化会影响生产。
- Bad, because 部署与重启无法完全自动化，仍需人工确认外部副作用。

## More Information

- `AGENT.md` 2、6、7、8 节
- `ecosystem.config.cjs`
- `config/agent.config.json`
- `.env.example`
- `src/health/healthService.ts`
- `src/feishuBot/server.ts`
- `openwiki/operations/deployment.md`
