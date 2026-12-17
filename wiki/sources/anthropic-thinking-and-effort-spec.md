---
title: "Source Summary: Anthropic Extended/Adaptive Thinking 与 Effort 规范"
type: source-summary
description: "提炼自 Anthropic 官方 extended-thinking.md、adaptive-thinking.md 与 effort.md，覆盖手动预算废弃边界、自适应思维、effort 五档位与缓存交互。"
created: "2026-12-17"
updated: "2026-12-17"
tags:
  - source/anthropic
  - protocol/thinking
  - depth/l2-operations
  - diataxis/reference
status: stable
sources:
  - id: anthropic-extended-thinking
    resource: "/raw/anthropic-extended-thinking.md"
  - id: anthropic-adaptive-thinking
    resource: "/raw/anthropic-adaptive-thinking.md"
  - id: anthropic-effort
    resource: "/raw/anthropic-effort.md"
generated: { by: "knowledge-compiler/antigravity", at: "2026-12-17T06:50:00Z" }
aliases: []
x-kc-corroborates:
  - "/wiki/concepts/dim2-explicit-extended-thinking.md"
  - "/wiki/concepts/dim4-adaptive-thinking-and-effort.md"
---

# Source Summary: Anthropic Extended/Adaptive Thinking 与 Effort 规范

## TL;DR
- **手动预算模式的代际分水岭**：`thinking: {"type": "enabled", "budget_tokens": N}`（`N >= 1024` 且通常 `< max_tokens`）在 Claude 4.6 上已废弃，在 **Claude 4.7+ 与 5.x 系列直接返回 HTTP 400**；而 Claude 4.5 及更早模型传 `type: "adaptive"` 同样返回 400。
- **自适应模式与可选性**：`thinking: {"type": "adaptive"}` 由模型逐轮自主决定是否思考，简单问题可能不输出 `thinking` 块；应用不能假设每轮 assistant 回复必以 `thinking` 开头。
- **五档 `output_config.effort`**：支持 `low`、`medium`、`high`、`xhigh`、`max`（其中 Opus 5.5 与 Haiku 5.5 默认 `medium`，其余多数默认 `high`）；`effort` 影响全部输出 Token（含文本、工具入参与思维链）。
- **缓存失效边界**：跨轮更改 `budget_tokens`、切换 `thinking` 模式或修改顶层 `output_config.effort` 均会使前缀缓存失效；仅按消息覆盖的 beta `output_config` 可保留缓存。

## 权威条款与 Wire Format 摘录
- **手动预算约束**（[extended-thinking.md](../../raw/anthropic-extended-thinking.md)）：
  - `budget_tokens` 最小值为 `1,024`，且非交错模式下必须严格小于 `max_tokens`（不能与 `max_tokens: 0` 缓存预热联用）。
  - 手动交错思维在 4.5/4.0 系列需 `interleaved-thinking-2025-05-14` beta 头；4.6 起自适应模式自动支持交错，无需 beta 头。
  - 手动模式要求请求末尾若存在 assistant 轮次，必须以 `thinking` 块开头；自适应模式取消了这一限制。
- **自适应与 Effort 约束**（[adaptive-thinking.md](../../raw/anthropic-adaptive-thinking.md)、[effort.md](../../raw/anthropic-effort.md)）：
  - `Claude Opus 5.5` 上自适应思维始终开启，传入 `thinking: {"type": "disabled"}` 在任意 effort 下均返回 400。
  - `Claude Sonnet 5.5` 支持 `thinking: {"type": "between_tools"}`（仅在 `low`/`medium`/`high` 有效，`xhigh`/`max` 返回 400）。
  - 推理 Token 统计位于 `usage.output_tokens_details.thinking_tokens`（流式场景仅在最终 `message_delta` 出现）。

## 版本快照与上游漂移线索
- **迁移漂移要点**：从 `type: "enabled"` + `budget_tokens` 向 `type: "adaptive"` + `output_config.effort` 迁移不仅是语法变化，更是行为变化（低 effort 或工具后续轮可能跳过 `thinking` 块）。
- **历史保留差异**：Claude Opus 4.5 及 4.6+ 模型会在上下文中保留历史轮次的 `thinking` 块并计入输入计费，而 Sonnet 4.5 / Haiku 4.5 及更早模型会剥离它们。

## 对 aigw-kit 的实现约束
- `aigw probe` 必须将 **Dim 2（显式 `enabled`）** 与 **Dim 4（`adaptive + effort`）** 分开探测：第三方兼容网关上，有的只认 `enabled`、有的只认 `adaptive`，甚至同名模型的不同上游路由前缀会出现一个 200 一个 400 的分歧。
- 探针判定 `adaptive` 时，不能因为某次简单提问没吐 `thinking` 块就误判失败，应构造需要多步推理的提示词并结合 `thinking_tokens` 统计或 `200 OK` 语义区分。

## 关联知识节点
- **关联实体**：[Anthropic Messages API](../entities/anthropic-messages-api.md)
- **核心概念**：[Dim 2: 显式扩展思维](../concepts/dim2-explicit-extended-thinking.md) · [Dim 3: Thinking 签名校验与多轮无损回传](../concepts/dim3-thinking-signature-roundtrip.md) · [Dim 4: 自适应思维与 Effort 分级控制](../concepts/dim4-adaptive-thinking-and-effort.md)
- **全景综合**：[六维协议兼容性矩阵与 aigw probe 架构综合](../synthesis/six-dim-protocol-compatibility-matrix.md)
