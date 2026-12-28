---
title: "Synthesis: 六维协议兼容性矩阵与 aigw probe 架构映射"
type: synthesis
description: "综合 Anthropic Messages API、OpenAI Responses API 与 OpenAI Chat Completions（含 Kimi 等推理扩展）23 份官方规范，确立三协议×六维正交兼容性矩阵、三态判定契约及 aigw probe / proxy / harness 工程映射。"
created: "2026-12-17"
updated: "2026-12-28"
tags:
  - synthesis/six-dim-matrix
  - aigw-kit/probe
  - protocol/anthropic-messages
  - protocol/openai-responses
  - protocol/openai-chat
  - depth/l3-principles
  - diataxis/explanation
status: stable
sources:
  - id: anthropic-working-with-messages
    resource: "/raw/anthropic-working-with-messages.md"
  - id: anthropic-streaming
    resource: "/raw/anthropic-streaming.md"
  - id: anthropic-extended-thinking
    resource: "/raw/anthropic-extended-thinking.md"
  - id: anthropic-adaptive-thinking
    resource: "/raw/anthropic-adaptive-thinking.md"
  - id: anthropic-effort
    resource: "/raw/anthropic-effort.md"
  - id: anthropic-tool-use
    resource: "/raw/anthropic-tool-use.md"
  - id: anthropic-prompt-caching
    resource: "/raw/anthropic-prompt-caching.md"
  - id: openai-streaming-responses
    resource: "/raw/openai-streaming-responses.md"
  - id: openai-reasoning
    resource: "/raw/openai-reasoning.md"
  - id: openai-function-calling
    resource: "/raw/openai-function-calling.md"
  - id: openai-prompt-caching
    resource: "/raw/openai-prompt-caching.md"
  - id: openai-chat-completions-overview
    resource: "/raw/openai-chat-completions-overview.md"
  - id: openai-chat-completions-create
    resource: "/raw/openai-chat-completions-create.md"
  - id: openai-chat-completions-streaming-events
    resource: "/raw/openai-chat-completions-streaming-events.md"
  - id: openai-migrate-to-responses
    resource: "/raw/openai-migrate-to-responses.md"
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
generated: { by: "knowledge-compiler/antigravity", at: "2026-12-28T04:08:00Z" }
aliases: ["Six-Dim Compatibility Matrix", "aigw probe Spec"]
x-kc-extends:
  - "/wiki/concepts/dim1-sse-streaming-state-machine.md"
  - "/wiki/concepts/dim2-explicit-extended-thinking.md"
  - "/wiki/concepts/dim3-thinking-signature-roundtrip.md"
  - "/wiki/concepts/dim4-adaptive-thinking-and-effort.md"
  - "/wiki/concepts/dim5-multi-turn-tool-use-loop.md"
  - "/wiki/concepts/dim6-prompt-caching-semantics.md"
---

# 🧬 Synthesis: 六维协议兼容性矩阵与 `aigw probe` 架构映射

## TL;DR
- **HTTP 200 ≠ 网关可用**：企业 AI 网关常在 200 响应背后静默吞掉 `thinking` 块、剥离 `signature`、忽略 `cache_control` 或因命名空间前缀分歧在 `adaptive + effort` 上触发硬性 400。
- **六维正交探测闭环**：任何待接入 Agent Harness 的网关路由都必须依次通过 SSE 状态机、显式 `enabled`、签名多轮回传、`adaptive + effort`、两轮 `tool_use` 与真实 `cache_read` 六维测试，输出 `PASS` / `DEGRADED` / `FAIL` 三态能力画像。
- **无采样参数基准**：自 Anthropic `anthropic-version: 2026-10-21` 与 Claude 4.7+ 起，携带 `temperature`/`top_p`/`top_k` 直接返回 400，探针默认 Payload 必须剥离采样参数。
- **原生透传优先铁律**：由于 `signature`、`adaptive + effort` 与 `cache_control` 在 OpenAI 与 Anthropic 协议间存在结构不对称，对 Claude Harness 路由应优先走原生 `/v1/messages` 透传。

---

## 全景对比矩阵 / 架构图

### 1. `aigw probe` 六维正交探测流水线

```mermaid
flowchart LR
    M["GET /v1/models 模型发现"] --> D1["Dim 1: SSE 流式状态机"]
    D1 --> D2["Dim 2: 显式 thinking.type=enabled"]
    D1 --> D4["Dim 4: adaptive + output_config.effort"]
    D2 --> D3["Dim 3: signature 生成与多轮原样回传"]
    D4 --> D3
    D3 --> D5["Dim 5: 两轮 tool_use -> tool_result 闭环"]
    D1 --> D6["Dim 6: 两轮大于 4096 Token 前缀缓存命中"]
    D5 --> CAP["Capability Manifest JSON"]
    D6 --> CAP
    CAP --> PROXY["aigw proxy 路由决策"]
    CAP --> HARNESS["aigw harness 客户端投影"]
```

### 2. 三协议×六维对比总表（Anthropic `/v1/messages` × OpenAI `/v1/responses` × OpenAI `/v1/chat/completions`）

| 探测维度 | Anthropic `/v1/messages` | OpenAI `/v1/responses` | OpenAI `/v1/chat/completions` (`openai-chat`) | 常见第三方网关静默降级 / 陷阱 | 概念节点 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Dim 1: 流式状态机** | `message_start` → `content_block_*` → `message_delta`(累计 usage) → `message_stop` | `response.created` → `response.output_text.delta` → `response.completed` | `chat.completion.chunk` + `finish_reason` + `stream_options.include_usage=true` (`choices: []` 末帧) + `data: [DONE]` | 忽略 `stream` 回整包；`openai-chat` 末帧带非标准空 choice (`usage_with_choice`)；流内 `error` 未拦截 | [Dim 1](../concepts/dim1-sse-streaming-state-machine.md) |
| **Dim 2: 思考可观测性** | `thinking: {"type": "enabled", "budget_tokens": >=1024}`（4.7+/5.x 报 400） | *(无手动 token 预算对象，统一由 `reasoning.effort` 引导)* | 默认请求观测 `delta.reasoning_content` / `message.reasoning_content` 与 `completion_tokens_details.reasoning_tokens`（K3 始终推理且不支持 `thinking`） | HTTP 200 但静默吞掉推理块；流式与非流式 `reasoning_text_mismatch`；误传旧式 `thinking` 触发 400 或被忽略 | [Dim 2](../concepts/dim2-explicit-extended-thinking.md) |
| **Dim 3: 推理多轮回传** | 流末发 `signature_delta`；多轮必须原样保留 `thinking`+`signature` | `store: false`/ZDR 下输出 `encrypted_content` 供多轮回传 | 无加密签名；Preserved Thinking 要求多轮与工具循环原样回传含明文 `reasoning_content` 的完整 `assistant` 消息 | 跨协议转译剥离 `signature`；中间件清洗 `reasoning_content` 导致第 2 轮 400 或推理断裂 | [Dim 3](../concepts/dim3-thinking-signature-roundtrip.md) |
| **Dim 4: 力度分级控制** | `thinking: {"type": "adaptive"}` + `output_config.effort` (`low`..`max`) | `reasoning: {"effort": "none".."max", "mode": "standard/pro"}` | 顶层 `reasoning_effort`（各模型子集，如 K3 `low/high/max`、K3.2-Flash `low..max`；禁止随意传 `null`） | 同名模型不同路由前缀一个 200 一个硬 400；`drop_params` 静默吞参数；中途切换力度破坏前缀缓存 | [Dim 4](../concepts/dim4-adaptive-thinking-and-effort.md) |
| **Dim 5: 工具循环** | `stop_reason: "tool_use"` + `tool_use.id` ↔ `tool_result.tool_use_id` | `type: "function_call"` + `call_id` ↔ `function_call_output.call_id` | `finish_reason: "tool_calls"` + `delta.tool_calls[].index` 拼接 + `role: "tool"` 匹配 `tool_call_id` | 文本吐伪 JSON；**思考开启时指定函数 `tool_choice` 合法报 400**（须用 `"auto"`/`"required"` 区分）；并行调用缺对 | [Dim 5](../concepts/dim5-multi-turn-tool-use-loop.md) |
| **Dim 6: 前缀缓存** | `cache_control` (`tools→system→messages`；阈值 `512`–`4096`)；查 `cache_read_input_tokens` | `prompt_cache_options` (`30m`/`12h`；阈值 `1024`)；查 `input_tokens_details.cached_tokens` | `prompt_cache_options`（OpenAI `30m` / Kimi `5m`/`1h`）；查 `prompt_tokens_details.{cached_tokens, cache_write_tokens}`（流式须 `include_usage=true`） | 未达阈值或分词器压缩偏小静默跳过；只回 200 不命中；`cache_creation=0` 但隐式 `cached_tokens>0` | [Dim 6](../concepts/dim6-prompt-caching-semantics.md) |

---

## 协议分歧与上游漂移审计

1. **代际切换引发的 400 陷阱（2026-10-21 ~ 2026-12 基线）**：
   - **采样参数废弃与锁定**：Anthropic 自 `2026-10-21` 与 Claude 4.7+ 起拒绝 `temperature`/`top_p`/`top_k`；Kimi K3 系列同样锁定 `temperature=1.0`、`top_p=0.95`、`n=1` 且 OpenAI 新模型会拒绝显式 `n=1`。因此所有协议的默认探针均须剥离采样与 `n` 参数。
   - **Thinking 控制参数向 `effort` 收敛**：Claude 4.7+/5.x 放弃 `thinking.type="enabled"` 转向 `adaptive + output_config.effort`；Kimi K3 系列放弃 K2 的 `thinking` 对象转向 OpenAI 顶层 `reasoning_effort`。因此 `aigw probe` 必须把 Dim 2 与 Dim 4 联合解读，不可用旧参数 400 否定整条路由。
2. **OpenAI 双端点与跨厂商现实分叉**：
   - OpenAI 官方将新能力（`reasoning.mode: "pro"`、原生 `encrypted_content`、GPT-6 Astra/GPT-6.1 Sol 函数调用）收敛至 `POST /v1/responses`，且 GPT-6.2+ 顶层 `instructions` 不计入前缀缓存。
   - 但跨厂商企业网关与多套编码 Agent Harness 仍以 `POST /v1/chat/completions`（`openai-chat`）为主战场，叠加 `reasoning_content` 与 `reasoning_effort` 形成跨厂商事实标准；同时需留意思考开启与指定函数 `tool_choice` 的官方 400 互斥约束。
3. **显式缓存 vs. 隐式 KV-Cache 的计费表象差异**：
   - 许多开源/企业网关底层复用隐式前缀 KV-Cache，写缓存字段始终为 `0`，但第 2 轮 `cache_read_input_tokens > 0` 或 `prompt_tokens_details.cached_tokens > 0`；探针判定须同时认可这两种 `PASS` 形态，严禁仅凭写缓存为 `0` 误判不支持缓存。

---

## 对 `aigw-kit` 模块的架构映射

1. **映射至 `aigw probe`**：
   - 每个模型产出结构化 `CapabilityManifest`：针对 Dim 1–6 各自记录 `status: "PASS" | "DEGRADED" | "FAIL"` 及协议级观测指标（Anthropic：`has_signature`、`cache_mode`、`supported_thinking_mode`；`openai-chat`：`usage_with_choice`、`stream_parity`、`has_reasoning_text`、`reasoning_tokens`、`call2_cached_tokens`）。
   - **默认探针安全参数**：系统提示词/长前缀构造 `>= 4,200` tokens（`openai-chat` 叠加 `25%` 字符冗余并以实测 `prompt_tokens` 复核）；不传采样参数与 `n`；工具测试采用随机哨兵值断言第 2 轮精确引用，并在 `openai-chat` 遇到指定函数 `tool_choice` 400 时结合 `tool_choice: "auto"` 区分协议互斥与网关故障。
2. **映射至 `aigw proxy`**：
   - 若上游 `/v1/messages` 在 Dim 1/3/5/6 为 `PASS`（或 Dim 3 为可无签名回传的 `DEGRADED`），代理配置生成强制选用**原生协议透传**而非跨协议转译。
   - 对 Dim 4 为 `FAIL` 的路由，禁止将其分配给默认发送 `adaptive + effort` 的官方槽位（防止客户端直接炸 400）。
3. **映射至 `aigw harness`**：
   - `Dim 5` 工具闭环可用作为进入任何编码 Agent Harness 候选池的硬前置门禁；
   - `Dim 6` 状态决定长程会话建议与压缩预算；
   - 面向通过标准聚合网关接入的 OpenAI 兼容 Harness（如配置为通用 `openai` 适配器的编码代理），优先生成标准 `openai-chat` 配置（使用 `reasoning_effort`、不依赖厂商私有 `/v1/files` `ms://` 或旧式 `thinking` 扩展），避免私有字段被网关静默忽略或返回 `503`。

---

## 关联知识节点
- **协议实体**：[Anthropic Messages API](../entities/anthropic-messages-api.md) · [OpenAI API Protocols](../entities/openai-api-protocols.md) · [OpenAI Chat Completions API](../entities/openai-chat-completions-api.md)
- **原始规范摘要**：[Anthropic Messages 与 Streaming](../sources/anthropic-messages-and-streaming-spec.md) · [Anthropic Thinking 与 Effort](../sources/anthropic-thinking-and-effort-spec.md) · [Anthropic Tool Use 与 Prompt Caching](../sources/anthropic-tool-use-and-caching-spec.md) · [OpenAI 六维协议官方指南](../sources/openai-six-dim-protocol-guides.md) · [OpenAI Chat Completions 官方协议参考](../sources/openai-chat-completions-spec.md) · [Kimi OpenAI-Chat 推理与工具扩展规范](../sources/kimi-openai-chat-extensions-spec.md)
- **六维核心概念**：[Dim 1](../concepts/dim1-sse-streaming-state-machine.md) · [Dim 2](../concepts/dim2-explicit-extended-thinking.md) · [Dim 3](../concepts/dim3-thinking-signature-roundtrip.md) · [Dim 4](../concepts/dim4-adaptive-thinking-and-effort.md) · [Dim 5](../concepts/dim5-multi-turn-tool-use-loop.md) · [Dim 6](../concepts/dim6-prompt-caching-semantics.md)
