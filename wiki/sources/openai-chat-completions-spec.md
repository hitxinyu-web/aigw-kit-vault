---
title: "Source Summary: OpenAI Chat Completions 官方协议参考"
type: source-summary
description: "提炼自 OpenAI 官方 Chat Completions Overview、Create Reference、Streaming Events 与 Migrate to Responses 指南，确立 /v1/chat/completions 六维基线规范。"
created: "2026-12-28"
updated: "2026-12-28"
tags:
  - source/openai
  - protocol/openai-chat
  - depth/l2-operations
  - diataxis/reference
status: stable
sources:
  - id: openai-chat-completions-overview
    resource: "/raw/openai-chat-completions-overview.md"
  - id: openai-chat-completions-create
    resource: "/raw/openai-chat-completions-create.md"
  - id: openai-chat-completions-streaming-events
    resource: "/raw/openai-chat-completions-streaming-events.md"
  - id: openai-migrate-to-responses
    resource: "/raw/openai-migrate-to-responses.md"
generated: { by: "knowledge-compiler/antigravity", at: "2026-12-28T04:05:00Z" }
aliases: ["OpenAI Chat Completions Spec", "POST /v1/chat/completions Spec"]
x-kc-corroborates:
  - "/wiki/concepts/dim1-sse-streaming-state-machine.md"
  - "/wiki/concepts/dim4-adaptive-thinking-and-effort.md"
  - "/wiki/concepts/dim5-multi-turn-tool-use-loop.md"
  - "/wiki/concepts/dim6-prompt-caching-semantics.md"
x-kc-complements:
  - "/wiki/sources/openai-six-dim-protocol-guides.md"
  - "/wiki/sources/kimi-openai-chat-extensions-spec.md"
---

# Source Summary: OpenAI Chat Completions 官方协议参考

## TL;DR
- **标准流式终态与用量尾帧**：`POST /v1/chat/completions` 在 `stream: true` 时发射 `object: "chat.completion.chunk"` 的 SSE 帧并以 `data: [DONE]` 结束；启用 `stream_options: {"include_usage": true}` 时，在 `[DONE]` 前追加一条 **`choices: []`（严格空数组）** 的汇总用量帧，其余 chunk 的 `usage` 为 `null`。
- **输出上限与采样参数演进**：`max_tokens` 已废弃且部分推理模型会直接拒绝，官方推荐使用 `max_completion_tokens`（涵盖可见文本与推理 tokens）；较新模型会拒绝显式传入 `n`（哪怕 `n=1`），并在开启推理时要求省略 `temperature`/`top_p`。
- **扁平 `reasoning_effort` 与 Responses 分歧**：Chat Completions 使用顶层 `reasoning_effort`（取值池 `none|minimal|low|medium|high|xhigh|max`，视模型而定），但同一模型在 Chat Completions 上可能拒绝 `max` 或显式 `null`，且标准 Schema 不暴露明文推理文本字段（仅在 `usage.completion_tokens_details.reasoning_tokens` 统计用量）。
- **工具选择与前缀缓存**：`tool_choice` 支持 `none`/`auto`/`required`、`allowed_tools` 及指定函数 `{"type": "function", "function": {"name": "..."}}`；GPT-5.6+ 支持 `prompt_cache_options: {"mode": "implicit|explicit", "ttl": "30m"}`（最多写 4 个断点、回溯 80 个断点），用量见 `usage.prompt_tokens_details.{cached_tokens, cache_write_tokens}`。

## 权威条款与 Wire Format 摘录

### 1. SSE 流式状态机与 `stream_options`（[openai-chat-completions-streaming-events.md](../../raw/openai-chat-completions-streaming-events.md)、[openai-chat-completions-create.md](../../raw/openai-chat-completions-create.md)）
- **Chunk 结构**（Schema `CreateChatCompletionStreamResponse`）：
  - `id`、`created`、`model`、`object: "chat.completion.chunk"`、`choices: [{ index, delta, finish_reason, logprobs }]`、`usage`（可选）、`obfuscation`（默认启用，可用 `stream_options.include_obfuscation: false` 关闭）。
  - `delta` 仅含增量字段：`role`、`content`、`refusal`、`tool_calls: [{ index, id, type: "function", function: { name, arguments } }]`、`audio`（deprecated `function_call`）。
  - `finish_reason` 枚举：`stop`、`length`、`tool_calls`、`content_filter`、`function_call`（已废弃）。
- **`stream_options.include_usage: true` 严格约定**：
  - 倒数第二帧（`data: [DONE]` 之前）携带全请求 `usage`，且 **`choices` 必须为空数组 `[]`**；
  - 若流被中断或取消，客户端可能收不到该最终 `usage` 帧。

### 2. 推理控制与输出上限（[openai-chat-completions-create.md](../../raw/openai-chat-completions-create.md)）
- **`max_completion_tokens`**：包含可见输出与 `reasoning_tokens` 的总上限；`max_tokens` 已标记为 deprecated，O 系列及部分推理模型直接拒绝 `max_tokens`。
- **`reasoning_effort`**：Schema 标注默认 `medium`，但省略时具体模型默认可能是 `none`；若客户端盲目注入 `medium` 可能意外开启推理并触发 `temperature`/`top_p` 400 冲突。Chat Completions 可能拒绝显式 `null`，且同一模型可能仅在 Responses API 接受 `max` 而在 Chat Completions 拒绝。
- **推理用量明细**：`usage.completion_tokens_details.reasoning_tokens`（与 `audio_tokens`、`text_tokens`、`accepted_prediction_tokens`、`rejected_prediction_tokens` 同级）。

### 3. 函数调用与工具约束（[openai-chat-completions-create.md](../../raw/openai-chat-completions-create.md)）
- **工具定义与选择**：`tools` 声明函数，默认 `parallel_tool_calls: true`；有工具时 `tool_choice` 默认 `auto`，无工具时默认 `none`。
- **`tool_choice` 形态**：
  - 枚举：`"none"` | `"auto"` | `"required"`
  - 子集约束：`{"type": "allowed_tools", "allowed_tools": {"mode": "auto|required", "tools": [...]}}`
  - 指定单函数：`{"type": "function", "function": {"name": "my_function"}}`
- **流式工具调用拼接**：`delta.tool_calls[]` 按 `index` 区分并发工具，需拼接字符串切片 `function.arguments` 并待流结束后反序列化校验。

### 4. Prompt Caching 契约（[openai-chat-completions-create.md](../../raw/openai-chat-completions-create.md)）
- **`prompt_cache_options`（GPT-5.6+）**：`{"mode": "implicit|explicit", "ttl": "30m"}`（Chat Completions 当前 `ttl` 仅列 `30m`）；支持块级 `prompt_cache_breakpoint`；单请求最多写 4 个断点（`implicit` 占 1 席），匹配最多回溯最近 80 个断点。
- **旧字段演进**：`prompt_cache_key` 取代 `user` 字段用于缓存路由；`prompt_cache_retention`（`in_memory` | `24h`）已标记为 deprecated，由 `prompt_cache_options.ttl` 替代。
- **用量明细**：`usage.prompt_tokens_details.cached_tokens` 与 `usage.prompt_tokens_details.cache_write_tokens`。

## 版本快照与上游漂移线索
- **向 Responses API 的战略倾斜**（[openai-chat-completions-overview.md](../../raw/openai-chat-completions-overview.md)、[openai-migrate-to-responses.md](../../raw/openai-migrate-to-responses.md)）：OpenAI 明确建议新项目直接采用 Responses API（支持服务端 `previous_response_id` 状态、语义化流事件、内置工具与无状态 `encrypted_content`），Chat Completions 定位为稳定兼容接口。
- **跨厂商事实标准的反转**：尽管 OpenAI 自身向 Responses 收敛，开源推理引擎与多家模型厂商仍将 `POST /v1/chat/completions` 作为默认开放协议，并在其上叠加 `reasoning_content` 等社区事实扩展（详见 [Kimi OpenAI-Chat 扩展规范](kimi-openai-chat-extensions-spec.md)）。

## 对 aigw-kit 的实现约束
- **`aigw probe --protocol openai-chat`（Dim 1）**：必须显式传 `stream_options: {"include_usage": true}` 并校验 `data: [DONE]` 闭环；当第三方网关在最终 `usage` 帧中返回非标准空 choice（`choices: [{"index": 0, "delta": {}, "finish_reason": null}]` 而非 `choices: []`）时，应标注为 `DEGRADED`（`usage_with_choice: true`）而非误报硬失败。
- **避免触发新模型硬 400**：默认探针不传 `n`、`temperature`、`top_p` 或显式 `reasoning_effort: null`；对 `max_tokens` vs. `max_completion_tokens` 需留意 O 系列/兼容网关的差异。
- **缓存字段双读**：Chat Completions 读取 `usage.prompt_tokens_details.cached_tokens`（与 Responses 的 `usage.input_tokens_details.cached_tokens` 区分）。

## 关联知识节点
- **关联实体**：[OpenAI Chat Completions API](../entities/openai-chat-completions-api.md) · [OpenAI API Protocols](../entities/openai-api-protocols.md)
- **姊妹信源**：[OpenAI 六维协议官方指南](openai-six-dim-protocol-guides.md) · [Kimi OpenAI-Chat 推理与工具扩展规范](kimi-openai-chat-extensions-spec.md)
- **核心概念**：[Dim 1](../concepts/dim1-sse-streaming-state-machine.md) · [Dim 2](../concepts/dim2-explicit-extended-thinking.md) · [Dim 3](../concepts/dim3-thinking-signature-roundtrip.md) · [Dim 4](../concepts/dim4-adaptive-thinking-and-effort.md) · [Dim 5](../concepts/dim5-multi-turn-tool-use-loop.md) · [Dim 6](../concepts/dim6-prompt-caching-semantics.md)
- **全景综合**：[六维协议兼容性矩阵与 aigw probe 架构综合](../synthesis/six-dim-protocol-compatibility-matrix.md)
