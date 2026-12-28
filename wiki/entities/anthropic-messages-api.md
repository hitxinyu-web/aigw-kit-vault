---
title: "Anthropic Messages API"
type: entity
description: "Anthropic 原生对话与推理协议（POST /v1/messages），涵盖 SSE 事件流、Extended/Adaptive Thinking、Tool Use 与 Prompt Caching。"
created: "2026-12-17"
updated: "2026-12-28"
tags:
  - entity/protocol
  - protocol/anthropic-messages
  - depth/l2-operations
  - diataxis/reference
status: stable
sources:
  - id: anthropic-working-with-messages
    resource: "/raw/anthropic-working-with-messages.md"
  - id: anthropic-streaming
    resource: "/raw/anthropic-streaming.md"
  - id: anthropic-adaptive-thinking
    resource: "/raw/anthropic-adaptive-thinking.md"
generated: { by: "knowledge-compiler/antigravity", at: "2026-12-28T04:10:00Z" }
aliases: ["POST /v1/messages", "Messages API"]
x-kc-complements:
  - "/wiki/entities/openai-api-protocols.md"
  - "/wiki/entities/openai-chat-completions-api.md"
---

# Anthropic Messages API

## TL;DR
- **核心端点与请求头**：主端点为 `POST /v1/messages`，标准请求头包含 `x-api-key`、`anthropic-version`（当前文档示例为 `2026-10-21`）与 `content-type: application/json`。
- **原生多维扩展**：在同一端点内原生承载 SSE 分块流、显式/自适应思维链（`thinking` + `output_config.effort`）、加密签名校验（`signature`）、客户端/服务端工具循环（`tool_use` / `tool_result`）与 `cache_control` 前缀缓存。
- **高版本代际破坏性变更**：Claude 4.7+ 与 5.x 系列已废弃 `thinking.type: "enabled"` 与采样参数（`temperature` / `top_p` / `top_k`），发送即返回 HTTP 400。
- **网关透传核心价值**：与 [OpenAI API Protocols](openai-api-protocols.md) 的跨协议转译不同，保留原生 `/v1/messages` 载荷是无损传递 `signature`、`adaptive+effort` 与 `cache_control` 的前提。

## 定位与接入契约
- **默认基地址**：`https://api.anthropic.com/v1/messages`（第三方网关或本地透传代理通常复用 `/v1/messages` 路径）。
- **必需请求字段**：`model`、`max_tokens`、`messages`（`role` 为 `"user"` / `"assistant"`）。
- **关键扩展请求字段**：
  - `stream: true`：启用基于 SSE 的分块事件流（详见 [Dim 1: SSE 流式状态机](../concepts/dim1-sse-streaming-state-machine.md)）。
  - `thinking` & `output_config.effort`：控制推理模式与力度（详见 [Dim 2](../concepts/dim2-explicit-extended-thinking.md)、[Dim 4](../concepts/dim4-adaptive-thinking-and-effort.md)）。
  - `tools` & `tool_choice`：声明工具 Schema 与调用策略（详见 [Dim 5](../concepts/dim5-multi-turn-tool-use-loop.md)）。
  - `cache_control`：顶层自动缓存或内容块显式缓存断点（详见 [Dim 6](../concepts/dim6-prompt-caching-semantics.md)）。

## 校验规则与已知边界
- **采样参数禁用**：在 Claude 4.7+、`claude-mythos-preview` 以及 API 版本 `2026-10-21` 起，请求中携带 `temperature`、`top_p`、`top_k` 将触发 HTTP 400 错误。
- **Thinking token 计入 `max_tokens`**：所有推理 Token 均计入总输出上限 `max_tokens`；若空间不足可能无可见文本输出。
- **跨平台特性差异**：例如 Amazon Bedrock (`bedrock-runtime`) 不支持顶层自动 `cache_control`（返回 HTTP 400），仅支持块级显式断点。

## 关联知识节点
- **实体对照**：[OpenAI API Protocols](openai-api-protocols.md) · [OpenAI Chat Completions API](openai-chat-completions-api.md)
- **原始信源**：[Anthropic Messages 与 Streaming 规范摘要](../sources/anthropic-messages-and-streaming-spec.md) · [Anthropic Thinking 与 Effort 规范摘要](../sources/anthropic-thinking-and-effort-spec.md) · [Anthropic Tool Use 与 Prompt Caching 规范摘要](../sources/anthropic-tool-use-and-caching-spec.md)
- **全景综合**：[六维协议兼容性矩阵与 aigw probe 架构综合](../synthesis/six-dim-protocol-compatibility-matrix.md)
