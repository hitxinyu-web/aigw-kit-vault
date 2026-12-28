---
title: "OpenAI API Protocols (Responses & Chat Completions)"
type: entity
description: "OpenAI 官方 Responses API（POST /v1/responses）与 Chat Completions 协议实体，覆盖语义流事件、reasoning.effort、函数调用与前缀缓存。"
created: "2026-12-17"
updated: "2026-12-28"
tags:
  - entity/protocol
  - protocol/openai-responses
  - protocol/openai-chat
  - depth/l2-operations
  - diataxis/reference
status: stable
sources:
  - id: openai-streaming-responses
    resource: "/raw/openai-streaming-responses.md"
  - id: openai-reasoning
    resource: "/raw/openai-reasoning.md"
  - id: openai-function-calling
    resource: "/raw/openai-function-calling.md"
  - id: openai-prompt-caching
    resource: "/raw/openai-prompt-caching.md"
  - id: openai-migrate-to-responses
    resource: "/raw/openai-migrate-to-responses.md"
generated: { by: "knowledge-compiler/antigravity", at: "2026-12-28T04:05:00Z" }
aliases: ["Responses API", "POST /v1/responses", "Chat Completions"]
x-kc-complements:
  - "/wiki/entities/anthropic-messages-api.md"
  - "/wiki/entities/openai-chat-completions-api.md"
---

# OpenAI API Protocols (Responses & Chat Completions)

## TL;DR
- **双协议并存但向 Responses 收敛**：官方明确推荐推理模型与工具调用优先使用 `POST /v1/responses`（部分新模型如 GPT-6 Astra 与 GPT-6.1 Sol 在 Chat Completions 下不支持函数调用）。
- **语义化流事件**：Responses API 通过 `stream=true` 输出强类型语义 SSE 事件（如 `response.created`、`response.output_text.delta`、`response.completed`、`error`）。
- **推理控制参数差异**：Responses API 使用 `reasoning: { effort, mode }`；Chat Completions 使用扁平的 `reasoning_effort` 字段。
- **无状态推理加密延续**：在 `store: false` 或 ZDR 模式下，Responses API 输出的推理项自动携带 `encrypted_content` 供后续多轮回传。

## 定位与接入契约
- **主端点与鉴权**：`https://api.openai.com/v1/responses`（及历史 `.../v1/chat/completions`），请求头采用 `Authorization: Bearer $OPENAI_API_KEY` 与 `Content-Type: application/json`。
- **核心请求参数**：
  - `model`、`input`（替代 `messages`，支持消息数组与 `function_call_output` 等 Typed Items）、`instructions`、`tools`。
  - `reasoning`：`{ "effort": "none|minimal|low|medium|high|xhigh|max", "mode": "standard|pro" }`。
  - `prompt_cache_options`（GPT-5.6+）：`{ "mode": "implicit|explicit", "ttl": "30m|12h" }`；旧模型使用 `prompt_cache_key` 与 `prompt_cache_retention`。

## 校验规则与已知边界
- **`max_output_tokens` 耗尽语义**：推理 Token 计入 `max_output_tokens`；耗尽时返回 `status: "incomplete"` 且 `incomplete_details.reason: "max_output_tokens"`，此时可能尚无可见文本。
- **模型级 `effort` 支持差异**：如 GPT-6 Astra / GPT-6.2 Astra 传入 `effort: "none"` 直接返回 HTTP 400；GPT-6.3 Astra 不支持 `mode: "pro"`。
- **Responses `instructions` 缓存陷阱**：GPT-6.2+ 中顶层 `instructions` 追加在 `input` 之后且不参与前缀缓存命中；可复用的系统指令应放在 `input` 首条 `developer` 消息中。

## 关联知识节点
- **实体对照**：[Anthropic Messages API](anthropic-messages-api.md) · [OpenAI Chat Completions API](openai-chat-completions-api.md)
- **原始信源**：[OpenAI 六维协议官方指南摘要](../sources/openai-six-dim-protocol-guides.md) · [OpenAI Chat Completions 官方协议参考](../sources/openai-chat-completions-spec.md)
- **全景综合**：[六维协议兼容性矩阵与 aigw probe 架构综合](../synthesis/six-dim-protocol-compatibility-matrix.md)
