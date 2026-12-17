---
title: "Source Summary: Anthropic Messages API 与 Streaming 规范"
type: source-summary
description: "提炼自 Anthropic 官方 working-with-messages.md 与 streaming.md，覆盖请求头、采样参数禁用、SSE 状态机与流式 delta 类型。"
created: "2026-12-17"
updated: "2026-12-17"
tags:
  - source/anthropic
  - protocol/sse
  - depth/l2-operations
  - diataxis/reference
status: stable
sources:
  - id: anthropic-working-with-messages
    resource: "/raw/anthropic-working-with-messages.md"
  - id: anthropic-streaming
    resource: "/raw/anthropic-streaming.md"
generated: { by: "knowledge-compiler/antigravity", at: "2026-12-17T06:50:00Z" }
aliases: []
x-kc-corroborates:
  - "/wiki/concepts/dim1-sse-streaming-state-machine.md"
---

# Source Summary: Anthropic Messages API 与 Streaming 规范

## TL;DR
- **标准请求契约**：`POST /v1/messages` 使用 `x-api-key` 与 `anthropic-version: 2026-10-21`；高版本模型（4.7+、Mythos Preview 及 `2026-10-21` 版本）禁止传入 `temperature` / `top_p` / `top_k`。
- **严格四段式 SSE 事件流**：`message_start` → 若干组 `(content_block_start → content_block_delta* → content_block_stop)` → `message_delta` → `message_stop`（期间可穿插 `ping` 或流内 `error`）。
- **四类核心 Delta 类型**：`text_delta`、`input_json_delta`（工具参数分片 JSON）、`thinking_delta`、`signature_delta`（紧邻 `content_block_stop` 前发送）。
- **用量累计语义**：`message_delta` 中携带的 `usage` token 计数为**累计值**（cumulative），而非增量值。

## 权威条款与 Wire Format 摘录
- **SSE 事件顺序与整块事件**（[streaming.md](../../raw/anthropic-streaming.md)）：
  - 每个 SSE 帧包含 `event: <type>` 及与之匹配的 JSON `data.type`。
  - `redacted_thinking`、服务端工具结果（如 `web_search_tool_result`）与 `fallback` 块整块到达，不产生 `content_block_delta`。
  - 流内错误示例：`event: error` + `data: {"type": "error", "error": {"type": "overloaded_error", "message": "Overloaded"}}`（对应非流式 HTTP 529）。
- **Delta Wire Format**：
  - 文本：`{"type": "content_block_delta", "index": 0, "delta": {"type": "text_delta", "text": "..."}}`
  - 工具入参：`{"type": "content_block_delta", "index": 1, "delta": {"type": "input_json_delta", "partial_json": "..."}}`
  - 思维文本：`{"type": "content_block_delta", "index": 0, "delta": {"type": "thinking_delta", "thinking": "..."}}`
  - 思维签名：`{"type": "content_block_delta", "index": 0, "delta": {"type": "signature_delta", "signature": "..."}}`
- **无采样参数约束**（[working-with-messages.md](../../raw/anthropic-working-with-messages.md)）：API 版本 `2026-10-21` 起，任何携带 `temperature`、`top_p`、`top_k` 的请求都会触发 HTTP 400。

## 版本快照与上游漂移线索
- **API 版本锚点**：`anthropic-version: 2026-10-21`（抓取日期 `2026-12-17`）。
- **演进方向**：官方明确要求客户端忽略未知 SSE 事件类型以保持向前兼容；同时新增了 `fallback` 块与 `thinking-binding-controls-2026-08-01` 下的 `input_transformations` 字段。

## 对 aigw-kit 的实现约束
- `aigw probe` 的默认最小请求 Payload **不得包含** `temperature`、`top_p`、`top_k`，避免在严格兼容 `2026-10-21` 的网关上触发误报 400。
- SSE 探针必须解析多 `index` 内容块，分别校验 `message_start`、`content_block_start/delta/stop`、`message_delta` 与 `message_stop` 的完整性。

## 关联知识节点
- **关联实体**：[Anthropic Messages API](../entities/anthropic-messages-api.md)
- **核心概念**：[Dim 1: SSE 流式状态机](../concepts/dim1-sse-streaming-state-machine.md) · [Dim 3: Thinking 签名校验与多轮无损回传](../concepts/dim3-thinking-signature-roundtrip.md)
- **全景综合**：[六维协议兼容性矩阵与 aigw probe 架构综合](../synthesis/six-dim-protocol-compatibility-matrix.md)
