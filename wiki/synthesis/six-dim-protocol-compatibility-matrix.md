---
title: "Synthesis: 六维协议兼容性矩阵与 aigw probe 架构映射"
type: synthesis
description: "综合 Anthropic Messages API 与 OpenAI API 11 份官方规范，确立六维正交兼容性矩阵、三态判定契约及 aigw probe / proxy / harness 工程映射。"
created: "2026-12-17"
updated: "2026-12-17"
tags:
  - synthesis/six-dim-matrix
  - aigw-kit/probe
  - protocol/anthropic-messages
  - protocol/openai-responses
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
generated: { by: "knowledge-compiler/antigravity", at: "2026-12-17T06:55:00Z" }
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

### 2. 六维协议对比总表（Anthropic Messages API vs. OpenAI Responses API）

| 探测维度 | Anthropic `/v1/messages` 权威契约 | OpenAI `/v1/responses` 权威契约 | 常见第三方网关静默降级 / 陷阱 | 概念节点 |
| :--- | :--- | :--- | :--- | :--- |
| **Dim 1: 流式状态机** | `message_start` → `content_block_*` → `message_delta`(累计 usage) → `message_stop` | `response.created` → `response.output_text.delta` → `response.completed` | 忽略 `stream: true` 回整包 JSON、缺终态事件、流内 `error` 未拦截 | [Dim 1](../concepts/dim1-sse-streaming-state-machine.md) |
| **Dim 2: 显式思维** | `thinking: {"type": "enabled", "budget_tokens": >=1024}`（4.7+/5.x 报 400） | *(无手动 token 预算对象，统一由 `reasoning.effort` 引导)* | HTTP 200 但静默吞掉 `thinking` 块；或误传 `budget_tokens < 1024` | [Dim 2](../concepts/dim2-explicit-extended-thinking.md) |
| **Dim 3: 签名回传** | 流末发 `signature_delta`；多轮回传必须完整保留 `thinking`+`signature` | `store: false`/ZDR 下输出 `encrypted_content` 供多轮回传 | 无 `signature`、跨协议转译剥离签名、或第 2 轮回传报 400 | [Dim 3](../concepts/dim3-thinking-signature-roundtrip.md) |
| **Dim 4: 自适应与力度** | `thinking: {"type": "adaptive"}` + `output_config.effort` (`low`..`max`) | `reasoning: {"effort": "none".."max", "mode": "standard\|pro"}` | 同名模型不同路由前缀一个 200 一个硬性 400；`drop_params` 静默失效 | [Dim 4](../concepts/dim4-adaptive-thinking-and-effort.md) |
| **Dim 5: 工具循环** | `stop_reason: "tool_use"` + `tool_use.id` ↔ `tool_result.tool_use_id` | `type: "function_call"` + `call_id` ↔ `function_call_output.call_id` | 文本吐伪 JSON、第 2 轮忽略结果死循环、并行调用未成对返回 | [Dim 5](../concepts/dim5-multi-turn-tool-use-loop.md) |
| **Dim 6: 前缀缓存** | `cache_control` (`tools→system→messages`；阈值 `512`–`4096`)；查 `cache_read_input_tokens` | `prompt_cache_options` (`30m`/`12h`；阈值 `1024`)；查 `cached_tokens` | 未达阈值静默跳过；只回 200 不命中；`cache_creation=0` 但隐式 `cache_read>0` | [Dim 6](../concepts/dim6-prompt-caching-semantics.md) |

---

## 协议分歧与上游漂移审计

1. **代际切换引发的 400 陷阱（2026-10-21 ~ 2026-12 基线）**：
   - **采样参数废弃**：`temperature`、`top_p`、`top_k` 在 Claude 4.7+ 与 `anthropic-version: 2026-10-21` 起直接返回 400；探针与代理必须默认不发送。
   - **Thinking 模式分裂**：Claude 4.5 及以前仅认 `type: "enabled"`，Claude 4.7+ 与 5.x 仅认 `type: "adaptive"`（且 Opus 5.5 禁用 `type: "disabled"` 返回 400），Sonnet 5.5 引入 `between_tools`。因此 `aigw probe` 必须把 Dim 2 与 Dim 4 联合解读，不可用单维 400 否定整条路由。
2. **OpenAI 端点漂移**：
   - 推理模型与函数调用持续向 `POST /v1/responses` 收敛（GPT-6 Astra / GPT-6.1 Sol 在 Chat Completions 上不支持函数调用）；且 GPT-6.2+ 的顶层 `instructions` 不再计入前缀缓存。
3. **显式缓存 vs. 隐式 KV-Cache 的计费表象差异**：
   - 许多开源/企业网关底层复用隐式前缀 KV-Cache，`cache_creation_input_tokens` 始终为 `0`，但第 2 轮 `cache_read_input_tokens > 0`；探针判定须同时认可这两种 `PASS` 形态，严禁仅凭 `cache_creation == 0` 误判不支持缓存。

---

## 对 `aigw-kit` 模块的架构映射

1. **映射至 `aigw probe`**：
   - 每个模型产出结构化 `CapabilityManifest`：针对 Dim 1–6 各自记录 `status: "PASS" | "DEGRADED" | "FAIL"`、观测指标（如 `has_signature`、`cache_mode: "explicit" | "implicit" | "none"`、`cache_read_tokens`、`supported_thinking_mode: "adaptive" | "enabled" | "none"`）。
   - **默认探针安全参数**：系统提示词构造 `>= 4,200` tokens 以穿透所有模型缓存门槛；不使用 `temperature`/`top_p`/`top_k`；工具测试采用确定性哨兵值断言第 2 轮引用结果。
2. **映射至 `aigw proxy`**：
   - 若上游 `/v1/messages` 在 Dim 1/3/5/6 为 `PASS`（或 Dim 3 为可无签名回传的 `DEGRADED`），代理配置生成强制选用**原生协议透传**而非跨协议转译。
   - 对 Dim 4 为 `FAIL` 的路由，禁止将其分配给 Claude Desktop 6.x 等默认发送 `adaptive + effort` 的官方槽位（防止客户端直接炸 400）。
3. **映射至 `aigw harness`**：
   - `Dim 5 == PASS` 作为进入任何编码 Agent Harness 候选池的硬前置门禁；
   - `Dim 6` 状态决定长程会话建议与压缩预算；
   - 面向 `Claude Code CLI` 可直通原始模型名，面向 `Claude Desktop` 则基于 `CapabilityManifest` 自动筛选可过审槽位。

---

## 关联知识节点
- **协议实体**：[Anthropic Messages API](../entities/anthropic-messages-api.md) · [OpenAI API Protocols](../entities/openai-api-protocols.md)
- **原始规范摘要**：[Anthropic Messages 与 Streaming](../sources/anthropic-messages-and-streaming-spec.md) · [Anthropic Thinking 与 Effort](../sources/anthropic-thinking-and-effort-spec.md) · [Anthropic Tool Use 与 Prompt Caching](../sources/anthropic-tool-use-and-caching-spec.md) · [OpenAI 六维协议官方指南](../sources/openai-six-dim-protocol-guides.md)
- **六维核心概念**：[Dim 1](../concepts/dim1-sse-streaming-state-machine.md) · [Dim 2](../concepts/dim2-explicit-extended-thinking.md) · [Dim 3](../concepts/dim3-thinking-signature-roundtrip.md) · [Dim 4](../concepts/dim4-adaptive-thinking-and-effort.md) · [Dim 5](../concepts/dim5-multi-turn-tool-use-loop.md) · [Dim 6](../concepts/dim6-prompt-caching-semantics.md)
