---
title: "Dim 2: 显式扩展思维（thinking.type=enabled）"
type: concept
description: "六维协议探针第 2 维：验证传统显式预算模式 thinking.type=enabled + budget_tokens 的支持度、静默吞没与代际 400 拒绝边界。"
created: "2026-12-17"
updated: "2026-12-17"
tags:
  - protocol/thinking
  - probe/dimension-2
  - depth/l2-operations
  - diataxis/explanation
status: stable
sources:
  - id: anthropic-extended-thinking
    resource: "/raw/anthropic-extended-thinking.md"
generated: { by: "knowledge-compiler/antigravity", at: "2026-12-17T06:52:00Z" }
aliases: ["Dim 2 Explicit Thinking", "thinking.type=enabled"]
x-kc-complements:
  - "/wiki/concepts/dim3-thinking-signature-roundtrip.md"
  - "/wiki/concepts/dim4-adaptive-thinking-and-effort.md"
---

# Dim 2: 显式扩展思维（thinking.type=enabled）

## TL;DR
- **协议定位与生命周期**：`thinking: {"type": "enabled", "budget_tokens": N}` 属于 Anthropic 传统手动预算模式；在 4.6 上已废弃，在 **4.7+ 与 5.x 系列返回 HTTP 400**。
- **预算硬约束**：`budget_tokens` 最小为 `1,024`，且非交错模式下必须严格小于 `max_tokens`（故不可与 `max_tokens: 0` 缓存预热联用）。
- **第三方网关现状**：大量非 Anthropic 原生推理网关仍沿用 `type: "enabled"` 触发模型推理，部分模型则会返回 HTTP 200 但**静默吞掉 `thinking` 块**。
- **探测必要性**：区分“网关不支持手动预算（正常 4.7+/5.x 语义）”与“网关接收参数却静默忽略思考链”的唯一方法。

## 协议定义与 Wire Format
- **请求负载**（[extended-thinking.md](../../raw/anthropic-extended-thinking.md)）：
  ```json
  {
    "max_tokens": 4096,
    "thinking": { "type": "enabled", "budget_tokens": 1024 }
  }
  ```
- **响应块结构**：正常情况下 `content` 数组包含 `{"type": "thinking", "thinking": "...", "signature": "..."}`（或 `redacted_thinking`）以及随后的 `text` / `tool_use` 块；用量明细见 `usage.output_tokens_details.thinking_tokens`。
- **手动交错兼容**：Claude 4.5 / 4.0 系列需请求头 `anthropic-beta: interleaved-thinking-2025-05-14`；Claude Opus 4.6 在手动模式下不支持交错思维。

## 判定标准（真支持 / 静默降级 / 硬错误）
| 判定等级 | 观测特征 | 工程解读 |
| :--- | :--- | :--- |
| **PASS（真支持）** | HTTP 200，且响应中实际包含 `type: "thinking"` 内容块（流式为 `thinking_delta`）或 `thinking_tokens > 0` | 该上游路由支持显式手动思维预算 |
| **DEGRADED（静默降级）** | HTTP 200，但既无 `thinking` 内容块也无 `thinking_tokens`（参数被上游剥离/忽略） | 可继续普通对话，但不能依赖显式预算控制深度 |
| **FAIL（硬错误 / 现代模型拒绝）** | 返回 HTTP 400（提示不支持 `type: "enabled"` 或网关参数报错） | 若同时支持 [Dim 4](dim4-adaptive-thinking-and-effort.md)，则属现代自适应模型路由；否则该路由不支持推理参数 |

## 最小探针设计与边界反例
- **最小探针**：设置 `max_tokens: 4096`、`thinking: {"type": "enabled", "budget_tokens": 1024}`，发送一道确定需要中间推理的多步算数/逻辑题（避免模型“零思考直答”干扰观测）。
- **边界反例**：
  - *`budget_tokens < 1024` 或 `>= max_tokens`*：探针自身参数违规会直接导致 HTTP 400 误判。
  - *原生 Claude 4.7+/5.x*：官方明确对 `type: "enabled"` 报 400，因此 Dim 2 的 `FAIL` 必须结合 [Dim 4](dim4-adaptive-thinking-and-effort.md) 的结果联合解释。

## 关联知识节点
- **实体与信源**：[Anthropic Messages API](../entities/anthropic-messages-api.md) · [Anthropic Thinking 与 Effort 规范](../sources/anthropic-thinking-and-effort-spec.md)
- **相邻维度**：[Dim 3: Thinking 签名校验与多轮无损回传](dim3-thinking-signature-roundtrip.md) · [Dim 4: 自适应思维与 Effort 分级控制](dim4-adaptive-thinking-and-effort.md)
- **全景综合**：[六维协议兼容性矩阵与 aigw probe 架构综合](../synthesis/six-dim-protocol-compatibility-matrix.md)
