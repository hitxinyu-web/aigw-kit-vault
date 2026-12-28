---
title: "Dim 2: 显式扩展思维（thinking.type=enabled）"
type: concept
description: "六维协议探针第 2 维：验证 Anthropic 显式预算 thinking.type=enabled 与 openai-chat 默认推理可观测性（reasoning_content / reasoning_tokens），界定静默吞没与代际 400 拒绝边界。"
created: "2026-12-17"
updated: "2026-12-28"
tags:
  - protocol/thinking
  - protocol/openai-chat
  - probe/dimension-2
  - depth/l2-operations
  - diataxis/explanation
status: stable
sources:
  - id: anthropic-extended-thinking
    resource: "/raw/anthropic-extended-thinking.md"
  - id: openai-chat-completions-create
    resource: "/raw/openai-chat-completions-create.md"
  - id: kimi-models-overview
    resource: "/raw/kimi-models-overview.md"
  - id: kimi-thinking-models
    resource: "/raw/kimi-thinking-models.md"
generated: { by: "knowledge-compiler/antigravity", at: "2026-12-28T04:08:00Z" }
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
- **OpenAI Chat Completions (`openai-chat`) 推理可观测性**（[openai-chat-completions-create.md](../../raw/openai-chat-completions-create.md)、[kimi-thinking-models.md](../../raw/kimi-thinking-models.md)、[kimi-models-overview.md](../../raw/kimi-models-overview.md)）：
  - **无统一 `budget_tokens` 对象**：OpenAI 官方 Chat Completions 仅通过 `usage.completion_tokens_details.reasoning_tokens` 报告推理消耗（总上限受 `max_completion_tokens` 约束，`max_tokens` 已废弃）；
  - **社区事实扩展 `reasoning_content`**：Kimi K3 等思考模型在 `choices[0].message.reasoning_content`（流式为 `delta.reasoning_content`）输出明文推理，且流式必先于 `content` 到达；
  - **K3 与 K2 差异**：Kimi K3 系列始终开启推理且**不支持 `thinking` 参数**（与 Claude 4.7+/5.x 拒绝 `thinking.type="enabled"` 类似），只需发送默认请求即可观测 `reasoning_content` 与 `reasoning_tokens`。

## 判定标准（真支持 / 静默降级 / 硬错误）
| 判定等级 | 观测特征（Anthropic `/v1/messages` / `openai-chat`） | 工程解读 |
| :--- | :--- | :--- |
| **PASS（真支持）** | Anthropic：返回 `type: "thinking"` 块或 `thinking_tokens > 0`；`openai-chat`：流式与非流式均观测到非空 `reasoning_content`/`reasoning` 文本或 `reasoning_tokens > 0` | 该上游路由具备真实推理输出或计数可观测性 |
| **DEGRADED（静默降级）** | HTTP 200，但既无思考文本块也无 `thinking_tokens`/`reasoning_tokens`（或流式与非流式出现 `reasoning_text_mismatch` 分歧） | 可继续普通对话，但不能依赖显式思考预算或推理链透传 |
| **FAIL（硬错误 / 现代模型拒绝）** | 返回 HTTP 400（提示不支持 `type: "enabled"` 或 `thinking` 参数报错） | 若同时支持 [Dim 4](dim4-adaptive-thinking-and-effort.md)，则属现代自适应/始终推理模型路由；否则该路由不支持推理参数 |

## 最小探针设计与边界反例
- **最小探针**：
  - Anthropic：设置 `max_tokens: 4096`、`thinking: {"type": "enabled", "budget_tokens": 1024}` 发送多步算数/逻辑题。
  - `openai-chat`：在不携带私有 `thinking` 对象的前提下（直接复用 Dim 1 流式请求并补测非流式），检查 `reasoning_content`/`reasoning` 文本及 `usage.completion_tokens_details.reasoning_tokens`，并核对流式与非流式的一致性（`stream_parity`）。
- **边界反例**：
  - *`budget_tokens < 1024` 或 `>= max_tokens`*：Anthropic 探针自身参数违规会直接导致 HTTP 400 误判。
  - *原生 Claude 4.7+/5.x 与 Kimi K3*：前者官方对 `thinking.type="enabled"` 报 400，后者明确声明不支持 `thinking` 字段；因此需结合 [Dim 4](dim4-adaptive-thinking-and-effort.md) 的结果联合解读。
  - *`max_tokens` 过小导致截断*：`reasoning_content` 与 `content` 共用输出上限，思考模型官方建议多步工具调用预留充足上限，避免推理阶段耗尽配额导致空正文。

## 关联知识节点
- **实体与信源**：[Anthropic Messages API](../entities/anthropic-messages-api.md) · [OpenAI Chat Completions API](../entities/openai-chat-completions-api.md) · [Anthropic Thinking 与 Effort 规范](../sources/anthropic-thinking-and-effort-spec.md) · [OpenAI Chat Completions 官方协议参考](../sources/openai-chat-completions-spec.md) · [Kimi OpenAI-Chat 推理与工具扩展规范](../sources/kimi-openai-chat-extensions-spec.md)
- **相邻维度**：[Dim 3: Thinking 签名校验与多轮无损回传](dim3-thinking-signature-roundtrip.md) · [Dim 4: 自适应思维与 Effort 分级控制](dim4-adaptive-thinking-and-effort.md)
- **全景综合**：[六维协议兼容性矩阵与 aigw probe 架构综合](../synthesis/six-dim-protocol-compatibility-matrix.md)
