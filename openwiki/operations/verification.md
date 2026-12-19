---
type: operations
title: 构建、测试与验收
description: 给出变更后的最小验证矩阵：build、限定根 tests 目录的 vitest、按模块聚焦测试、自然语言 golden cases，以及文档改动的验证方式。
tags: [testing, verification, vitest, build, golden-set]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-19T17:52:54.740Z
sources:
  - id: openwiki-source-573045ebdb6009ccb0012e33
    resource: repo://AGENT.md
  - id: openwiki-source-c271ad758e2f438ff0c18e80
    resource: repo://docs/worktree-governance.md
  - id: openwiki-source-5b54a58d1b51cd490b0e7162
    resource: repo://package.json
  - id: openwiki-source-bc3124680cd82cec3ac5d08c
    resource: repo://tests/decisionGolden.test.ts
  - id: openwiki-source-fbadcd8591b65031efaaedce
    resource: repo://vitest.config.ts
generated: { by: "claude-code", at: "2026-12-19T17:52:54.740Z" }
---

# 构建、测试与验收

这个仓库没有 ESLint/Prettier，验证主要靠 TypeScript 编译和 Vitest。每次改动至少回答两个问题：编译是否通过，以及被改模块的相邻测试是否覆盖了新的失败路径。

## 基础命令

```powershell
npm run build
npx vitest run --dir tests
```

`npm run build` 执行 `tsc -p tsconfig.json`；Vitest 使用 Node 环境。[构建与测试脚本](../../package.json#L58-L59) [Vitest 配置](../../vitest.config.ts#L1-L5)

仓库里可能存在 `.worktrees/` 或 `.claude/worktrees/` 等镜像目录，因此优先用 `--dir tests` 限定根测试目录，避免误扫历史 worktree 的测试文件。[基础验证约定](../../AGENT.md#L802-L813)

## 按模块聚焦

| 改动范围 | 至少跑什么 |
|---|---|
| 工具 schema / 运行时 / 飞书路由 | `feishuBotTools`、`feishuBotReportStore`、`feishuCardDelivery`、`agentRuntimeToolRegistry`，并核对 SDK 与 HTTP 两条路径 |
| Agent 学习或 planner hint | `agentLearningStore`、`agentRuntimeLlmPlanner`、`feishuBotTools`，并人工复核 hints 不含 raw reason、URL、路径或 token |
| 链接维护 LLM 展示 | `linkRegistryMaintenanceSession`、`linkRegistryAuditReviewLlm`、`cliLoadEnvSource`、相关 `feishuBotTools` 用例 |
| crawler | 优先 source/fixture 测试；真实后台抓取需先授权 |
| 库存快照 | builder、strict reader、query、card、Bot 工具和 group-review CLI，覆盖 `null`/零值与日期一致性 |
| 写操作 | preview、确认、拒绝、重复确认、失败、readback/审计 |
| Daily Mission | 审批与 run 一致性、持久化幂等、二次确认卡、artifact 隔离、journal/audit 更新 |

完整命令清单见 [按模块聚焦测试示例](../../AGENT.md#L815-L827) 与 [验证要求](../../AGENT.md#L833-L842)。

## 自然语言决策的 golden set

自然语言到工具参数的回归用例放在 `tests/nl-decision-golden/`，由 `decisionGolden.test.ts` 读取全部 JSON case 并跑 rule-based builder。[golden 测试入口](../../tests/decisionGolden.test.ts#L8-L16) 新增折扣歧义、同款组范围、reportQuery 错误等语义能力时，应同步添加可读、稳定的 golden case，而不是只补一个实现测试。[golden set 说明](../../AGENT.md#L831-L831)

## 数据补抓后的验收

访问页或历史数据补抓完成后的验收不是「命令退出码为 0」。必须读取每个 `公域数据上下文_<runDate>.json` 的 `date`，再检查同目录三份访问数据 JSON 是否存在、可解析、`collection.complete === true` 且 `rowCount > 0`。不能按目录名推断业务数据日。[补抓验收口径](../../AGENT.md#L829-L829)

## 文档与 Wiki 改动的验证

文档改动不需要跑业务测试，但不能跳过基本校验：

1. `npm run build` 仍应通过，确认没有误改 TypeScript。
2. `git diff --check` 检查空白和冲突标记。
3. 逐条核对新增 Markdown 的相对链接能落到真实文件；ADR 编号、状态和索引一致。
4. 若更新 OpenWiki，用 OpenWiki 生命周期完成页面与 Claims，不手改 `.claims`、`.run.json` 或生成的索引。

## 合并前检查

功能、修复和文档治理都应先在独立 worktree 完成，验证通过后再按明确指令合入。合并前要求目标 worktree 干净、`git diff master..<branch>` 只包含预期文件、build 和相关测试通过；需要 PM2 生效时，合并后再执行明确的重启和日志检查。[Worktree 验证与合并约定](../../docs/worktree-governance.md#L98-L125)
