---
title: "Dim 3: Thinking 签名校验与多轮无损回传"
type: concept
description: "六维协议探针第 3 维：验证 Anthropic signature、OpenAI Responses encrypted_content 与 openai-chat 明文 reasoning_content（Preserved Thinking）在多轮回传中的完整性与网关容忍度。"
created: "2026-12-17"
updated: "2026-12-28"
tags:
  - protocol/thinking
  - protocol/passthrough
  - protocol/openai-chat
  - probe/dimension-3
  - depth/l2-operations
  - diataxis/explanation
status: stable
sources:
  - id: anthropic-streaming
    resource: "/raw/anthropic-streaming.md"
  - id: anthropic-adaptive-thinking
    resource: "/raw/anthropic-adaptive-thinking.md"
  - id: anthropic-extended-thinking
    resource: "/raw/anthropic-extended-thinking.md"
  - id: openai-reasoning
    resource: "/raw/openai-reasoning.md"
  - id: kimi-thinking-models
    resource: "/raw/kimi-thinking-models.md"
  - id: kimi-tool-calls
    resource: "/raw/kimi-tool-calls.md"
generated: { by: "knowledge-compiler/antigravity", at: "2026-12-28T04:08:00Z" }
aliases: ["Dim 3 Signature Roundtrip", "encrypted_content", "Preserved Thinking"]
x-kc-corroborates:
  - "/wiki/concepts/dim2-explicit-extended-thinking.md"
  - "/wiki/concepts/dim5-multi-turn-tool-use-loop.md"
---

# Dim 3: Thinking 签名校验与多轮无损回传

## TL;DR
- **官方完整性契约**：Anthropic 在每次流式 `thinking` 块结束前发送 `signature_delta` 校验完整性；在多轮（尤其是工具循环）中，必须将完整的 `thinking` 块（含 `signature`）及 `redacted_thinking` **原封不动**传回。
- **跨协议转译杀手**：若代理走 `Anthropic → OpenAI → Anthropic` 转译，`signature` 字段极易被剥离或篡改，导致下一轮多轮工具调用被严格校验方直接拒绝。
- **第三方网关的混合现实**：许多第三方兼容网关能返回 `thinking` 文本但不生成 `signature`；有的允许客户端无签名回传，有的则在回传缺签名/空签名时报错 `400`。
- **OpenAI 对应机制**：OpenAI Responses API 在 `store: false` 或 ZDR 无状态模式下通过推理项上的 `encrypted_content` 字段完成等价的多轮上下文延续。

## 协议定义与 Wire Format
- **Anthropic 签名块结构**（[streaming.md](../../raw/anthropic-streaming.md)）：
  - `content_block_start`: `{"type": "thinking", "thinking": "", "signature": ""}`
  - `content_block_delta`: 若干 `thinking_delta`，紧接在 `content_block_stop` 前发出 `{"type": "signature_delta", "signature": "..."}`。
  - 注：当设置 `display: "omitted"` 时，仍会开块并发送空 `thinking_delta` + 单条 `signature_delta` 后关块。
- **多轮 Turn Structure 差异**（[adaptive-thinking.md](../../raw/anthropic-adaptive-thinking.md)、[extended-thinking.md](../../raw/anthropic-extended-thinking.md)）：
  - 手动模式强制要求启用思考请求中的最终 assistant 轮次必须以 `thinking` 块开头；自适应模式取消该约束，但仍要求**已存在的 `thinking` 块必须未经修改地回传**。
- **OpenAI 无状态等价字段**（[openai-reasoning.md](../../raw/openai-reasoning.md)）：在 `store: false` / ZDR 下，响应 `output` 中的推理项默认包含 `encrypted_content`，下一轮需随历史一并回传。
- **OpenAI Chat Completions (`openai-chat`) 明文保留式思考（Preserved Thinking）**（[kimi-thinking-models.md](../../raw/kimi-thinking-models.md)、[kimi-tool-calls.md](../../raw/kimi-tool-calls.md)）：
  - 标准 Chat Completions 不携带加密 `signature` 或 `encrypted_content`，而是以明文 `reasoning_content`（部分网关作 `reasoning`）与 `content` 同级存放在 `assistant` 消息中。
  - Kimi K3 / K3.1 Pro 等思考模型始终启用 Preserved Thinking，官方要求多轮对话与工具调用必须把 API 返回的完整 `assistant` 消息（含 `reasoning_content` 与 `tool_calls`）原样追加回 `messages`；同时需注意 `reasoning_content` 会计入上下文长度与 token 计费。

## 判定标准（真支持 / 静默降级 / 硬错误）
| 判定等级 | 观测特征（三协议对照） | 工程解读 |
| :--- | :--- | :--- |
| **PASS（回传完整通过）** | Anthropic：返回非空 `signature` 且第 2 轮原样回传 HTTP 200；`openai-chat`：第 1 轮采集到可回放 `reasoning_content`，第 2 轮原样回传完整 `assistant` 消息返回 HTTP 200 且精确应答哨兵值 | 完美兼容原生客户端及严格的多轮/工具 Harness 推理延续 |
| **DEGRADED（无签名或应答偏差）** | Anthropic：有 `thinking` 文本但无 `signature`，原样回传仍 HTTP 200；`openai-chat`：第 2 轮回传 HTTP 200 但应答未匹配哨兵值（或无思考文本可回放标记 `SKIPPED`） | 大多数工具循环可通，但需留意客户端本地签名校验或上下文退化 |
| **FAIL（回传报错）** | 第 2 轮原样回传 `thinking` / `reasoning_content`（或剥离后）触发 HTTP 400 / 校验失败 | 无法稳定承载带思考的多轮 Agent 循环，代理层必须识别并做特定清洗策略 |

## 最小探针设计与边界反例
- **最小探针（两轮闭合）**：
  1. 第 1 轮触发思考输出，检查是否收到非空 `signature`（Anthropic）或 `reasoning_content`（`openai-chat`）；
  2. 第 2 轮将第 1 轮完整的 assistant 消息（一字不改，仅驻留内存不落盘）作为历史追加新 user 哨兵指令发出，检验多轮回传是否返回 HTTP 200 且精确命中哨兵值。
- **边界反例**：
  - *无前置思考文本*：如果第 1 轮因模型未触发思考而无 `thinking` / `reasoning_content`（仅有 `reasoning_tokens` 计数），Dim 3 应标记为 `SKIPPED`（无可回放推理文本），不能误报为回传失败。
  - *跨工具回合剥离 `reasoning_content`*：许多老旧中间件会在构造 `tool_calls` 历史消息时只保留 `role`/`content`/`tool_calls` 而丢弃 `reasoning_content`，在严格要求 Preserved Thinking 的模型上会直接触发 400 或推理断裂。

## 关联知识节点
- **实体与信源**：[Anthropic Messages API](../entities/anthropic-messages-api.md) · [OpenAI API Protocols](../entities/openai-api-protocols.md) · [OpenAI Chat Completions API](../entities/openai-chat-completions-api.md) · [Anthropic Messages 与 Streaming 规范](../sources/anthropic-messages-and-streaming-spec.md) · [Anthropic Thinking 与 Effort 规范](../sources/anthropic-thinking-and-effort-spec.md) · [Kimi OpenAI-Chat 推理与工具扩展规范](../sources/kimi-openai-chat-extensions-spec.md)
- **相邻维度**：[Dim 1: SSE 流式状态机](dim1-sse-streaming-state-machine.md) · [Dim 2: 显式扩展思维](dim2-explicit-extended-thinking.md) · [Dim 5: 多轮 Tool Use 工具循环](dim5-multi-turn-tool-use-loop.md)
- **全景综合**：[六维协议兼容性矩阵与 aigw probe 架构综合](../synthesis/six-dim-protocol-compatibility-matrix.md)
