---
type: operations
title: 部署、运行与健康检查
description: 记录 PM2 两个常驻进程、Node/tsx 运行方式、环境变量分组、output 与审计产物、/health 浅层检查，以及重启和真实操作的外部副作用边界。
tags: [deployment, pm2, health, runtime, operations]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-19T17:52:54.740Z
sources:
  - id: openwiki-source-573045ebdb6009ccb0012e33
    resource: repo://AGENT.md
  - id: openwiki-source-87edf52527e063c564cfed05
    resource: repo://ecosystem.config.cjs
  - id: openwiki-source-5b54a58d1b51cd490b0e7162
    resource: repo://package.json
  - id: openwiki-source-28224aee5503f8c65c465557
    resource: repo://src/audit/storage.ts
  - id: openwiki-source-5fcc66bc9afa865a646d613d
    resource: repo://src/feishuBot/server.ts
  - id: openwiki-source-ed54cce459c133b5f4166c4d
    resource: repo://src/health/healthService.ts
  - id: openwiki-source-ed9481e3e3769670995075b9
    resource: repo://src/publicTraffic/paths.ts
  - id: openwiki-source-98d5ddb014a0fd4d678f6f2a
    resource: repo://tsconfig.json
generated: { by: "claude-code", at: "2026-12-19T17:52:54.740Z" }
---

# 部署、运行与健康检查

生产不是容器编排，而是 Windows 主机上的两个 PM2 常驻进程加一个可复用浏览器登录态。部署改动前先确认自己改的是进程入口、配置、输出目录还是外部依赖，这四类问题的排查路径不同。

## 两个 PM2 进程

`ecosystem.config.cjs` 定义了两个应用：[PM2 应用定义](../../ecosystem.config.cjs#L6-L45)

| 应用 | cwd / 入口 | 说明 |
|---|---|---|
| `mt-feishu-bot` | 仓库根目录，`src/cli/feishuBotSdk.ts` | 飞书 SDK 长连接，Node 以 `--import tsx` 直接跑 TypeScript |
| `mt-rental-price-agent` | `vendor/rental-price-agent`，`scripts/playwright-runner.js daemon start --port=9223` | 租赁价浏览器 daemon |

`mt-feishu-bot` 设置了 `kill_timeout: 3000`，给审计 flush 留出退出时间；日志写到 `output/feishu-bot-sdk.out.log` 与 `.err.log`。

## 构建与运行时

项目是 ESM + TypeScript，`tsconfig.json` 使用 `ES2022`、`NodeNext`、`strict`，构建输出到 `dist/`。[TypeScript 配置](../../tsconfig.json#L1-L15) 日常开发直接用 `tsx` 运行 CLI，不需要先 build；`npm run build` 执行 `tsc -p tsconfig.json`，`npm test` 执行 `vitest run`。[构建与测试脚本](../../package.json#L58-L59)

## 配置与敏感数据

环境变量按用途分组：飞书应用/投递、飞书 Bot、LLM、输出与外挂技能、外部业务接口、Audit Logger。[变量分组与安全规则](../../AGENT.md#L868-L887) 仓库只提交 `.env.example`；`.env`、`.env.*`、浏览器 profile、租赁技能本地状态都被 git 忽略。

主业务配置在 `config/agent.config.json`：后台 URL、`1d/7d/30d` 周期、分页大小、`outputDir`、`browserProfileDir`、商品 ID 映射路径和导出/曝光 URL。[主配置字段](../../config/agent.config.json#L1-L10)

## 输出与审计产物

默认 `outputDir` 是 `output`。日报按运行日期写到 `output/<runDate>/`，生命周期与 daemon 快照写到 `output/state/`；审计产物写到 `output/audit/`，包括按日 raw JSONL、retry queue、isolate 和 replay lease。[日报路径工厂](../../src/publicTraffic/paths.ts#L29-L67) [审计存储路径](../../src/audit/storage.ts#L118-L132)

审计关闭时序必须保持 `ingest 750ms < flush 1500ms < PM2 kill_timeout 3000ms`，否则进程可能在本地/远程审计写完前被 PM2 结束。[关闭时序](../../AGENT.md#L504-L504)

## /health 能回答什么

HTTP 入口暴露 `GET /health`：整体 `fail` 返回 503，`ok`/`warn` 返回 200。[健康检查路由](../../src/feishuBot/server.ts#L1192-L1196) 检查项包括进程、配置文件、输出目录、最新日报上下文、关键 state 文件、link daemon catalog 快照和租赁 daemon ping；daemon ping 默认 1500ms 超时。[健康检查聚合](../../src/health/healthService.ts#L126-L148) [daemon 探测](../../src/health/healthService.ts#L104-L118)

这是浅层只读 readiness，不会访问真实业务页面、不会执行 SaaS 写操作，也不等于完整 `/health/deep`。它能说明进程和本地依赖是否可用，不能证明业务数据是最新的。

## 重启与真实操作的边界

PM2 重启、真实飞书消息、真实抓取、daemon 启停和商品写操作都有外部副作用，只有在明确授权后才执行。[运行边界](../../AGENT.md#L864-L864) [开发禁止项](../../AGENT.md#L767-L767)

测试通过不等于生产可用：生产还依赖 `.env`、飞书应用配置、浏览器登录态、业务后台可达性和账号权限。部署后要验证的是真实进程状态、日志和 `/health`，而不是把单测结果当成线上证据。
