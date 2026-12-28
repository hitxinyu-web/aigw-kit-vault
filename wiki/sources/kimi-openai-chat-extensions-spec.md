---
title: "Source Summary: Kimi OpenAI-Chat 推理与工具扩展规范"
type: source-summary
description: "提炼自 Kimi 开放平台 8 份官方 Markdown 规范，记录思考模型在 /v1/chat/completions 上的 reasoning_content、Preserved Thinking、reasoning_effort、tool_choice 互斥约束与上下文缓存契约。"
created: "2026-12-28"
updated: "2026-12-28"
tags:
  - source/kimi
  - protocol/openai-chat
  - protocol/thinking
  - depth/l2-operations
  - diataxis/reference
status: stable
sources:
  - id: kimi-chat-completions-api
    resource: "/raw/kimi-chat-completions-api.md"
  - id: kimi-models-overview
    resource: "/raw/kimi-models-overview.md"
  - id: kimi-thinking-models
    resource: "/raw/kimi-thinking-models.md"
  - id: kimi-reasoning-effort
    resource: "/raw/kimi-reasoning-effort.md"
  - id: kimi-streaming-output
    resource: "/raw/kimi-streaming-output.md"
  - id: kimi-tool-calls
    resource: "/raw/kimi-tool-calls.md"
  - id: kimi-tool-choice
    resource: "/raw/kimi-tool-choice.md"
  - id: kimi-context-caching
    resource: "/raw/kimi-context-caching.md"
generated: { by: "knowledge-compiler/antigravity", at: "2026-12-28T04:05:00Z" }
aliases: ["Kimi Chat Completions Spec", "Kimi K3 Protocol Spec"]
x-kc-corroborates:
  - "/wiki/concepts/dim1-sse-streaming-state-machine.md"
  - "/wiki/concepts/dim2-explicit-extended-thinking.md"
  - "/wiki/concepts/dim3-thinking-signature-roundtrip.md"
  - "/wiki/concepts/dim4-adaptive-thinking-and-effort.md"
  - "/wiki/concepts/dim5-multi-turn-tool-use-loop.md"
  - "/wiki/concepts/dim6-prompt-caching-semantics.md"
x-kc-complements:
  - "/wiki/sources/openai-chat-completions-spec.md"
---

# Source Summary: Kimi OpenAI-Chat 推理与工具扩展规范

## TL;DR
- **`reasoning_content` 与 Preserved Thinking**：思考模型在 `POST /v1/chat/completions` 上通过与 `content` 同级的 `reasoning_content`（流式为 `delta.reasoning_content`）输出推理链且必先于 `content`/`tool_calls` 到达；K3 系列始终开启保留式思考，多轮与工具调用必须原样回传完整 `assistant` 消息（含 `reasoning_content` 与 `tool_calls`）。
- **K3 与 K2 的代际参数反转**：`kimi-k3` / `kimi-k3.1-pro` / `kimi-k3.2-flash` **不支持 `thinking` 参数**，改用 OpenAI 顶层 `reasoning_effort`（K3/K3.1-Pro 支持 `low|high|max`；K3.2-Flash 支持 `low|medium|high|xhigh|max`，默认均为 `max`）；而 K2 系列支持 `thinking` 但不支持 `reasoning_effort`。
- **指定函数 `tool_choice` 与思考模式硬互斥**：官方文档明确规定，**思考开启时传入指定函数 `tool_choice: {"type": "function", "function": {"name": "..."}}` 会返回 HTTP 400**（`tool_choice 'specified' is incompatible with thinking enabled`），K3 仅支持 `"auto"` / `"none"` / `"required"`（而 K2 传 `"required"` 会报错）。
- **固定采样参数与双档上下文缓存**：K3 系列固定 `temperature=1.0`、`top_p=0.95`、`n=1`、`presence_penalty=0`、`frequency_penalty=0`，传入其他值会报错；缓存通过 `prompt_cache_options: {"mode": "implicit", "ttl": "5m|1h"}` 控制，命中与写入在 `usage.prompt_tokens_details.{cached_tokens, cache_write_tokens}` 互斥统计（流式需 `stream_options.include_usage=true`）。

## 权威条款与 Wire Format 摘录

### 1. K3 vs. K2 模型参数矩阵（[kimi-models-overview.md](../../raw/kimi-models-overview.md)、[kimi-reasoning-effort.md](../../raw/kimi-reasoning-effort.md)）
| 参数 | `kimi-k3` / `kimi-k3.1-pro` | `kimi-k3.2-flash` | `kimi-k2.7-code` / `kimi-k2.6` |
| :--- | :--- | :--- | :--- |
| 上下文窗口 | `1M` tokens | `1M` tokens | `256K` tokens |
| `thinking` | **不支持**（始终推理） | **不支持**（始终推理） | 可省略（默认开启思考） |
| `reasoning_effort` | `low` / `high` / `max`（默认 `max`） | `low` / `medium` / `high` / `xhigh` / `max`（默认 `max`） | **不支持** |
| `tool_choice` | `"auto"` / `"none"` / `"required"` | `"auto"` / `"none"` / `"required"` | 传 `"required"` 会报错 |
| 固定参数（勿覆盖） | `temperature=1.0`, `top_p=0.95`, `n=1`, penalties=`0` | 同左 | 同左（K2.6 非思考 `temperature=0.6`） |

### 2. 流式输出与 `reasoning_content` 约定（[kimi-chat-completions-api.md](../../raw/kimi-chat-completions-api.md)、[kimi-streaming-output.md](../../raw/kimi-streaming-output.md)、[kimi-thinking-models.md](../../raw/kimi-thinking-models.md)）
- **帧序契约**：开启 `stream: true` 与 `stream_options: {"include_usage": true}` 后，SSE 依次下发：
  1. 起始帧：`delta: {"role": "assistant", "content": ""}`
  2. 思考增量：`delta: {"reasoning_content": "..."}`（必先于 `content` 与 `tool_calls` 出现）
  3. 正文或工具增量：`delta: {"content": "..."}` 或 `delta: {"tool_calls": [{ index, id, type, function: { name, arguments } }]}`
  4. 汇总用量帧：`choices: []` + 顶层 `usage`（含 `completion_tokens_details.reasoning_tokens` 与 `prompt_tokens_details.{cached_tokens, cache_write_tokens}`）
  5. 结束哨兵：`data: [DONE]`
- **SDK 兼容提示**：标准 OpenAI SDK 的 `ChoiceDelta` 与 `ChatCompletionMessage` 类型未声明 `reasoning_content`，Python 需用 `hasattr`/`getattr` 读取；`reasoning_content` 与 `content` 共享 `max_tokens` 上限，官方建议多步工具调用设 `max_tokens >= 16000`。

### 3. 工具循环与 `tool_choice` 约束（[kimi-tool-calls.md](../../raw/kimi-tool-calls.md)、[kimi-tool-choice.md](../../raw/kimi-tool-choice.md)）
- **两轮严格顺序**：`finish_reason == "tool_calls"` 时，必须先将原始 `choice.message`（完整包含 `tool_calls` 与 `reasoning_content`）追加至 `messages`，随后为每个 `tool_call` 紧跟一条 `role: "tool"` 且 `tool_call_id == tool_call.id` 的消息；数量不匹配或缺失 `assistant` 消息会报 `tool_call_id not found`。
- **指定函数 400 约束**：在思考开启状态下传入 `tool_choice: {"type": "function", "function": {"name": "..."}}` 官方直接返回 HTTP 400（`tool_choice 'specified' is incompatible with thinking enabled`）。
- **缓存无关性**：按请求粒度调整 `tool_choice` **不会破坏前缀缓存**；但会话中途切换 `reasoning_effort` **会破坏前缀缓存**。

### 4. 上下文缓存与多模态扩展（[kimi-context-caching.md](../../raw/kimi-context-caching.md)、[kimi-chat-completions-api.md](../../raw/kimi-chat-completions-api.md)）
- **TTL 与写缓存拆分**：Chat Completions 默认 `5m` TTL，可通过 `prompt_cache_options: {"mode": "implicit", "ttl": "5m" | "1h"}` 选择；`5m` 与 `1h` 缓存互不互通，首次写入锁定 TTL，有效期内命中自动免费续期。
- **Usage 互斥核算**：在 Chat Completions 与 Responses 中，`cached_tokens`、`cache_write_tokens` 与未缓存输入互斥，三者之和等于 `usage.prompt_tokens`（区别于 Anthropic Messages 的 `input_tokens` 不含缓存读写）；Kimi 原生端点另在响应头提供 `Msh-Usage-Cache-Write-Tokens-5m` / `Msh-Usage-Cache-Write-Tokens-1h`。
- **多模态文件引用**：除标准 `data:image/...;base64,...` 外，Kimi 原生端点额外支持 `image_url`/`video_url` 的 `ms://<file_id>` 文件引用（依赖服务端 `/v1/files` 上传端点）。

## 版本快照与上游漂移线索
- **从私有 `thinking` 向标准 `reasoning_effort` 统一**：K3 系列放弃了 K2.x 的私有 `thinking` 对象，直接对齐 OpenAI 顶层 `reasoning_effort`，显著降低了跨厂商网关与通用 OpenAI Harness 的适配摩擦。
- **三协议并行暴露**：Kimi 开放平台同时提供 `/v1/chat/completions`、`/v1/responses` 与 `/anthropic/v1/messages`，但不同第三方聚合网关往往仅暴露或转译其中的 `/v1/chat/completions` 子集，且不一定实现 `ms://<file_id>`（`/v1/files`）或 K2 私有 `thinking` 字段。

## 对 aigw-kit 的实现约束
- **`aigw probe --protocol openai-chat`（Dim 5 关键发现）**：若探针强制发送 `tool_choice: {"type": "function", "function": {"name": "..."}}`，在始终开启思考的 K3 类模型上会命中官方 400 约束（并非网关不支持工具调用）；诊断报告与 Harness 准入门禁必须区分“强制指定单工具 400”与“`tool_choice: "auto"` / `"required"` 的真实 Agent 工具闭环能力”。
- **探针采样参数与预算**：面向思考模型时必须省略 `temperature`、`top_p`、`n` 及 penalty 参数，并为 `max_tokens` 预留足够空间容纳 `reasoning_content + content`。
- **Harness 协议选型（通用 `openai` vs. 厂商专有适配器）**：面对仅实现标准 OpenAI Chat Completions 契约的聚合网关，Harness 配置优先选用通用 `openai` 适配器（发送标准 `reasoning_effort`、不依赖 `/v1/files` `ms://` 上传），可规避私有扩展被静默忽略或上传接口 503 的风险。

## 关联知识节点
- **关联实体**：[OpenAI Chat Completions API](../entities/openai-chat-completions-api.md) · [OpenAI API Protocols](../entities/openai-api-protocols.md)
- **姊妹信源**：[OpenAI Chat Completions 官方协议参考](openai-chat-completions-spec.md)
- **核心概念**：[Dim 1](../concepts/dim1-sse-streaming-state-machine.md) · [Dim 2](../concepts/dim2-explicit-extended-thinking.md) · [Dim 3](../concepts/dim3-thinking-signature-roundtrip.md) · [Dim 4](../concepts/dim4-adaptive-thinking-and-effort.md) · [Dim 5](../concepts/dim5-multi-turn-tool-use-loop.md) · [Dim 6](../concepts/dim6-prompt-caching-semantics.md)
- **全景综合**：[六维协议兼容性矩阵与 aigw probe 架构综合](../synthesis/six-dim-protocol-compatibility-matrix.md)
