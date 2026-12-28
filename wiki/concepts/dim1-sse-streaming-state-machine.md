---
title: "Dim 1: SSE 流式状态机与事件完整性"
type: concept
description: "六维协议探针第 1 维：对比 Anthropic 四段式 SSE、OpenAI Responses 语义流与 OpenAI Chat Completions chunk 流，定义流中断、假流式、尾帧用量与乱序检测契约。"
created: "2026-12-17"
updated: "2026-12-28"
tags:
  - protocol/sse
  - protocol/openai-chat
  - probe/dimension-1
  - depth/l2-operations
  - diataxis/explanation
status: stable
sources:
  - id: anthropic-streaming
    resource: "/raw/anthropic-streaming.md"
  - id: openai-streaming-responses
    resource: "/raw/openai-streaming-responses.md"
  - id: openai-chat-completions-streaming-events
    resource: "/raw/openai-chat-completions-streaming-events.md"
  - id: openai-chat-completions-create
    resource: "/raw/openai-chat-completions-create.md"
  - id: kimi-streaming-output
    resource: "/raw/kimi-streaming-output.md"
generated: { by: "knowledge-compiler/antigravity", at: "2026-12-28T04:08:00Z" }
aliases: ["Dim 1 SSE Streaming"]
x-kc-complements:
  - "/wiki/concepts/dim2-explicit-extended-thinking.md"
  - "/wiki/concepts/dim3-thinking-signature-roundtrip.md"
---

# Dim 1: SSE 流式状态机与事件完整性

## TL;DR
- **Anthropic 流式四段式**：必须依次出现 `message_start` → `content_block_start`/`content_block_delta`/`content_block_stop` → `message_delta` → `message_stop`（其间允许 `ping` 与流内 `error`）。
- **OpenAI Responses 终态判定**：必须收到 `response.completed` 才能确认响应完整，仅收到 `response.output_text.done` 不代表全局成功；需显式处理 `response.incomplete` / `response.failed`。
- **增量载荷类型分化**：Anthropic 用 `delta.type` 区分 `text_delta`、`input_json_delta`、`thinking_delta`、`signature_delta`；OpenAI 用顶层语义事件名区分。
- **探针核心价值**：大量劣质网关对 `stream=true` 返回非标准 JSON 帧、缺失 `message_stop` 或将 `usage` 置空，`aigw probe` 必须在第 1 维即拦截“伪流式”。

## 协议定义与 Wire Format
- **Anthropic SSE 帧格式**（[streaming.md](../../raw/anthropic-streaming.md)）：
  - `event: message_start`（携带空 `content` 的 `Message` 骨架）
  - `event: content_block_start`（含 `index` 与 `content_block.type`）
  - `event: content_block_delta`（含 `index` 与 `delta`）
  - `event: content_block_stop`（含 `index`）
  - `event: message_delta`（携带 `stop_reason` 与**累计型** `usage`）
  - `event: message_stop`（流正常关闭信号）
- **OpenAI Responses SSE 关键事件**（[openai-streaming-responses.md](../../raw/openai-streaming-responses.md)）：
  - `response.created` → `response.output_text.delta` / `response.function_call_arguments.delta` → `response.completed`（或 `response.incomplete` / `response.failed` / `error`）。
- **OpenAI Chat Completions (`openai-chat`) SSE 帧格式**（[openai-chat-completions-streaming-events.md](../../raw/openai-chat-completions-streaming-events.md)、[openai-chat-completions-create.md](../../raw/openai-chat-completions-create.md)、[kimi-streaming-output.md](../../raw/kimi-streaming-output.md)）：
  - 每帧为 `object: "chat.completion.chunk"`，通过 `choices[0].delta` 下发增量（`role`、`reasoning_content` 先于 `content` / `tool_calls`），并在终结块携带非空 `finish_reason`（`stop` / `tool_calls` / `length` / `content_filter`）。
  - 启用 `stream_options: {"include_usage": true}` 时，官方约定在 `data: [DONE]` 前额外发送一条 **`choices: []`（严格空数组）** 的汇总 `usage` 帧，其余帧 `usage` 为 `null`；最后以 `data: [DONE]` 结束。

## 判定标准（真支持 / 静默降级 / 硬错误）
| 判定等级 | 观测特征（Anthropic `/v1/messages` 口径） | 观测特征（`openai-chat` `/v1/chat/completions` 口径） | 对下游 Harness 的影响 |
| :--- | :--- | :--- | :--- |
| **PASS（真支持）** | `Content-Type: text/event-stream`；完整出现 `message_start`、`content_block_start/delta/stop`、`message_delta`、`message_stop`，且 `index` 闭环 | 完整收到 `chat.completion.chunk` 增量、合法 `finish_reason`、`choices: []` 汇总 `usage`（含 `prompt_tokens`/`completion_tokens`）及 `data: [DONE]` | 可安全承载实时 UI 输出、流式工具 JSON 拼接与精确用量统计 |
| **DEGRADED（静默降级）** | 返回 HTTP 200 但为整包 JSON（忽略 `stream: true`），或缺少 `message_stop` / `message_delta.usage` 为空 | 流式结束但缺少 `usage` 统计，或在最终 `usage` 帧中附带非标准空 choice（`choices: [{"index": 0, "delta": {}, "finish_reason": null}]`） | 流式累加器可能丢失 Token/缓存统计，或触发严格解析器报错 |
| **FAIL（硬错误）** | 非 2xx HTTP 状态、流中途断连未见终态事件、或返回流内 `event: error` | 非 2xx HTTP 状态、缺失 `data: [DONE]` 或 `finish_reason`、中途断连、或返回 `event: error` / JSON `error` | 无法用于交互式编码代理，需禁用流式或切换上游路由 |

## 最小探针设计与边界反例
- **最小探针**：发送 `stream: true` + 简短文本请求（不包含 `temperature`/`top_p`/`top_k`；`openai-chat` 同步附带 `stream_options: {"include_usage": true}`），逐帧解析 SSE `event:` 与 `data:` JSON，验证状态机转换闭环、`ping` / 未知事件容错以及 `data: [DONE]` 终态。
- **典型边界反例**：
  - *流内错误*：HTTP 状态码已为 200，但流中抛出 `event: error`（如 `overloaded_error`）或 JSON 内嵌 `error`，探针不可只看 HTTP 状态码。
  - *无 delta 整块*：Anthropic 的 `redacted_thinking` 或 `web_search_tool_result` 仅发 `start` 与 `stop` 而无 `delta`，状态机不能因 delta 计数为 0 而误报异常。
  - *`openai-chat` 尾帧非标准空 choice*：大量第三方兼容网关在发送最终 `usage` 帧时返回 `choices: [{"index": 0, "delta": {}, "finish_reason": null}]` 而非规范要求的 `choices: []`；`aigw probe` 将其记为 `usage_with_choice: true` 并判 `DEGRADED`，避免把可正常运行的流式路由误判为 `FAIL`。

## 关联知识节点
- **实体与信源**：[Anthropic Messages API](../entities/anthropic-messages-api.md) · [OpenAI API Protocols](../entities/openai-api-protocols.md) · [OpenAI Chat Completions API](../entities/openai-chat-completions-api.md) · [Anthropic Messages 与 Streaming 规范](../sources/anthropic-messages-and-streaming-spec.md) · [OpenAI 六维协议官方指南](../sources/openai-six-dim-protocol-guides.md) · [OpenAI Chat Completions 官方协议参考](../sources/openai-chat-completions-spec.md) · [Kimi OpenAI-Chat 推理与工具扩展规范](../sources/kimi-openai-chat-extensions-spec.md)
- **其他维度**：[Dim 3: Thinking 签名校验与多轮无损回传](dim3-thinking-signature-roundtrip.md) · [Dim 5: 多轮 Tool Use 工具循环](dim5-multi-turn-tool-use-loop.md)
- **全景综合**：[六维协议兼容性矩阵与 aigw probe 架构综合](../synthesis/six-dim-protocol-compatibility-matrix.md)
