---
title: "OpenAI Chat Completions API (openai-chat)"
type: entity
description: "POST /v1/chat/completions 协议实体与跨厂商推理扩展契约，覆盖 OpenAI 官方规范及 Kimi 等推理模型生态在流式、reasoning_content、reasoning_effort、tool_calls 与前缀缓存上的通用与差异边界。"
created: "2026-12-28"
updated: "2026-12-28"
tags:
  - entity/protocol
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
  - id: kimi-chat-completions-api
    resource: "/raw/kimi-chat-completions-api.md"
  - id: kimi-models-overview
    resource: "/raw/kimi-models-overview.md"
  - id: kimi-thinking-models
    resource: "/raw/kimi-thinking-models.md"
  - id: kimi-tool-choice
    resource: "/raw/kimi-tool-choice.md"
  - id: kimi-context-caching
    resource: "/raw/kimi-context-caching.md"
generated: { by: "knowledge-compiler/antigravity", at: "2026-12-28T04:05:00Z" }
aliases: ["openai-chat", "POST /v1/chat/completions", "Chat Completions API"]
x-kc-complements:
  - "/wiki/entities/openai-api-protocols.md"
  - "/wiki/entities/anthropic-messages-api.md"
---

# OpenAI Chat Completions API (`openai-chat`)

## TL;DR
- **多厂商网关的事实通用语**：虽然 OpenAI 自身将最新能力向 `POST /v1/responses` 倾斜，但 `POST /v1/chat/completions` 仍是跨厂商企业 AI 网关与多套编码 Agent Harness（如采用 OpenAI-compatible 模式的客户端）最广泛依赖的传输协议。
- **标准底座 + 推理扩展双层结构**：底座遵循 OpenAI `messages` → `choices[0].message` / `choices[0].delta` + `data: [DONE]` 契约；推理模型生态在此之上形成以 `reasoning_content`（输出与多轮原样回传）和顶层 `reasoning_effort` 为核心的事实扩展层。
- **流式用量与尾帧差异**：官方约定 `stream_options: {"include_usage": true}` 在 `[DONE]` 前发一条 `choices: []` 的汇总用量帧；部分兼容网关会在该帧塞入空 `delta: {}` choice，客户端与探针必须识别并区分严格符合与轻度退化。
- **思考模式与 `tool_choice` 的硬约束**：思考开启时（如 Kimi K3 系列），强制指定单个函数对象 `tool_choice: {"type": "function", "function": {"name": "..."}}` 可能触发合法的 HTTP 400，实际 Agent 运行时依赖 `tool_choice: "auto"` 或 `"required"`。

## 定位与接入契约
- **端点与鉴权**：`POST <base_url>/chat/completions`，`Authorization: Bearer <token>`，`Content-Type: application/json`。
- **核心请求字段**：
  - `model`、`messages`（`system`/`developer`/`user`/`assistant`/`tool`）、`stream`、`stream_options: {"include_usage": true}`。
  - 输出上限：`max_completion_tokens`（OpenAI 新标准，涵盖可见输出与推理 tokens）或 `max_tokens`（广泛兼容但被部分 OpenAI 推理模型废弃）。
  - 推理控制：顶层 `reasoning_effort`（OpenAI 全集 `none|minimal|low|medium|high|xhigh|max`；各模型仅支持子集，例如 Kimi K3/K3.1-Pro 为 `low|high|max`，K3.2-Flash 为 `low|medium|high|xhigh|max`）。
  - 工具调用：`tools`（`type: "function"`）、`tool_choice`（`"none"` | `"auto"` | `"required"` | `allowed_tools` | 指定函数对象）、`parallel_tool_calls`。
  - 缓存配置：`prompt_cache_options: {"mode": "implicit|explicit", "ttl": ...}`（OpenAI 支持 `30m`，Kimi 支持 `5m`/`1h`）、`prompt_cache_key`。
- **核心响应字段**：
  - 非流式：`choices[0].message.{role, content, reasoning_content?, tool_calls?}`、`finish_reason`、`usage`。
  - 流式：`object: "chat.completion.chunk"`、`choices[0].delta.{role?, content?, reasoning_content?, tool_calls?}`、`finish_reason`，末帧 `choices: []` + `usage`，随后 `data: [DONE]`。
  - 用量明细：`usage.completion_tokens_details.reasoning_tokens`、`usage.prompt_tokens_details.{cached_tokens, cache_write_tokens}`。

## 校验规则与已知边界
- **明文 `reasoning_content` 回传（无加密签名）**：与 Anthropic `signature` 或 OpenAI Responses `encrypted_content` 不同，Chat Completions 推理生态默认在 `assistant` 消息中明文携带 `reasoning_content`；开启 Preserved Thinking 的模型（如 Kimi K3 系列）要求多轮与工具调用将完整 `assistant` 消息原样回传，否则质量退化或直接报 400。
- **采样参数锁定**：部分推理模型锁定 `temperature`、`top_p`、`n` 及 penalty 参数（如 K3 系列固定 `temperature=1.0`、`top_p=0.95`、`n=1`），显式传入不同值甚至显式 `n=1` 都可能被拒绝；默认请求应省略上述字段。
- **指定函数 `tool_choice` 互斥**：思考开启时传入指定函数 `tool_choice` 在 Kimi 官方规范中明确返回 HTTP 400（`tool_choice 'specified' is incompatible with thinking enabled`），而 K2 系列传 `"required"` 会报错。
- **缓存失效不对称性**：切换 `reasoning_effort` 会破坏前缀缓存命中；切换 `tool_choice` 不破坏前缀缓存。
- **通用协议 vs. 厂商专有扩展**：厂商直连适配器往往依赖私有字段（如 K2 `thinking` 对象、`/v1/files` `ms://<file_id>` 上传、私有元数据头）；经由第三方聚合网关接入时，这些私有扩展可能被静默忽略或返回 `503`，应优先采用标准 `openai-chat` 契约并由 `aigw probe --protocol openai-chat` 白盒核验。

## 关联知识节点
- **姊妹实体**：[OpenAI API Protocols (Responses & Chat Completions)](openai-api-protocols.md) · [Anthropic Messages API](anthropic-messages-api.md)
- **原始信源**：[OpenAI Chat Completions 官方协议参考](../sources/openai-chat-completions-spec.md) · [Kimi OpenAI-Chat 推理与工具扩展规范](../sources/kimi-openai-chat-extensions-spec.md)
- **六维核心概念**：[Dim 1](../concepts/dim1-sse-streaming-state-machine.md) · [Dim 2](../concepts/dim2-explicit-extended-thinking.md) · [Dim 3](../concepts/dim3-thinking-signature-roundtrip.md) · [Dim 4](../concepts/dim4-adaptive-thinking-and-effort.md) · [Dim 5](../concepts/dim5-multi-turn-tool-use-loop.md) · [Dim 6](../concepts/dim6-prompt-caching-semantics.md)
- **全景综合**：[六维协议兼容性矩阵与 aigw probe 架构综合](../synthesis/six-dim-protocol-compatibility-matrix.md)
