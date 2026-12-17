---
title: "Source Summary: OpenAI 六维协议官方指南"
type: source-summary
description: "提炼自 OpenAI 官方 streaming-responses.md、reasoning.md、function-calling.md 与 prompt-caching.md，建立与 Anthropic 协议的基准对照。"
created: "2026-12-17"
updated: "2026-12-17"
tags:
  - source/openai
  - protocol/openai-responses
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
generated: { by: "knowledge-compiler/antigravity", at: "2026-12-17T06:50:00Z" }
aliases: []
x-kc-corroborates:
  - "/wiki/concepts/dim1-sse-streaming-state-machine.md"
  - "/wiki/concepts/dim4-adaptive-thinking-and-effort.md"
  - "/wiki/concepts/dim5-multi-turn-tool-use-loop.md"
  - "/wiki/concepts/dim6-prompt-caching-semantics.md"
---

# Source Summary: OpenAI 六维协议官方指南

## TL;DR
- **语义流式终态判定**：Responses API 规定不能仅凭 `response.output_text.done` 认定成功，必须收到 `response.completed` 才确认整条响应完整；若流意外中断未见终态事件应标记为不完整。
- **双模式与多档位推理**：Responses API 支持 `reasoning.effort`（`none|minimal|low|medium|high|xhigh|max`，视模型而定）与 `reasoning.mode`（`standard|pro`），推理量统计在 `usage.output_tokens_details.reasoning_tokens`。
- **无状态推理加密延续**：在 `store: false` 或 ZDR 模式下，输出自动包含 `encrypted_content` 供后续回合回传。
- **Strict Function Calling 与新代际缓存**：`strict: true` 依赖 Structured Outputs（`additionalProperties: false` 且全部属性必填）；GPT-5.6+ 缓存支持 `prompt_cache_options: {mode, ttl}`（`30m`/`12h`，最小 `1,024` 可见 tokens），用量读取 `usage.input_tokens_details.cached_tokens`。

## 权威条款与 Wire Format 摘录
- **Streaming 关键事件**（[openai-streaming-responses.md](../../raw/openai-streaming-responses.md)）：`response.created`、`response.output_text.delta`、`response.function_call_arguments.delta`、`response.completed`、`response.incomplete`、`response.failed`、`error`。
- **Reasoning 参数与不完整状态**（[openai-reasoning.md](../../raw/openai-reasoning.md)）：
  - 若 `max_output_tokens` 在推理阶段耗尽，响应返回 `status: "incomplete"` 与 `incomplete_details.reason: "max_output_tokens"`，且 `output_text` 可能为空。
  - GPT-6 模型支持 `reasoning.context` 控制多轮是否重渲染历史推理。
- **Function Calling 多轮回合**（[openai-function-calling.md](../../raw/openai-function-calling.md)）：
  - 模型输出 `type: "function_call"`（含 `call_id`、`name`、`arguments`）；客户端将 `response.output` 原样拼入下一轮 `input`，并追加 `{"type": "function_call_output", "call_id": ..., "output": ...}`。
- **Prompt Caching 差异**（[openai-prompt-caching.md](../../raw/openai-prompt-caching.md)）：
  - GPT-5.6+ 最多每请求创建 4 次缓存写入（`implicit` 占 1 席，`explicit` 使用 `prompt_cache_breakpoint: {"mode": "explicit", "ttl": "30m|12h"}`）；旧模型仅支持隐式缓存并需稳定的 `prompt_cache_key`（每 key 建议 ≤15 RPM）。

## 版本快照与上游漂移线索
- **从 Chat Completions 向 Responses API 迁移**：OpenAI 明确标注 GPT-6 Astra / GPT-6.1 Sol 在 Chat Completions 上不支持函数调用，且新特性（`prompt_cache_options`、`reasoning.mode: "pro"`、原生 `encrypted_content`）均以 Responses API 为主战场。
- **`instructions` 计费位置漂移**：GPT-6.2 起 Responses 顶层 `instructions` 追加在 `input` 尾部，不再参与前缀缓存命中。

## 对 aigw-kit 的实现约束
- `aigw probe` 若同时支持 OpenAI 协议探测，需明确区分 `/v1/responses` 与传统 `/v1/chat/completions`，并识别 `status: "incomplete"`（防止把推理阶段耗尽 Token 误判为普通空响应）。
- 也正因 OpenAI 与 Anthropic 在 `signature`/`encrypted_content`、`cache_control`、`adaptive+effort` 上的深层结构不对称，当下游 Harness 为 Claude 系列时，`aigw proxy` 应优先走原生 `/v1/messages` 透传，避免跨协议转译造成语义丢失。

## 关联知识节点
- **关联实体**：[OpenAI API Protocols](../entities/openai-api-protocols.md)
- **核心概念**：[Dim 1: SSE 流式状态机](../concepts/dim1-sse-streaming-state-machine.md) · [Dim 4: 自适应思维与 Effort 分级控制](../concepts/dim4-adaptive-thinking-and-effort.md) · [Dim 5: 多轮 Tool Use 工具循环](../concepts/dim5-multi-turn-tool-use-loop.md) · [Dim 6: Prompt Caching 前缀缓存语义](../concepts/dim6-prompt-caching-semantics.md)
- **全景综合**：[六维协议兼容性矩阵与 aigw probe 架构综合](../synthesis/six-dim-protocol-compatibility-matrix.md)
