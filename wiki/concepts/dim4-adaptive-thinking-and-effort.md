---
title: "Dim 4: 自适应思维与 Effort 分级控制"
type: concept
description: "六维协议探针第 4 维：规范 Anthropic thinking.type=adaptive + output_config.effort、OpenAI Responses reasoning.effort 与 openai-chat 顶层 reasoning_effort 的跨代际兼容判定。"
created: "2026-12-17"
updated: "2026-12-28"
tags:
  - protocol/adaptive-thinking
  - protocol/effort
  - protocol/openai-chat
  - probe/dimension-4
  - depth/l2-operations
  - diataxis/explanation
status: stable
sources:
  - id: anthropic-adaptive-thinking
    resource: "/raw/anthropic-adaptive-thinking.md"
  - id: anthropic-effort
    resource: "/raw/anthropic-effort.md"
  - id: openai-reasoning
    resource: "/raw/openai-reasoning.md"
  - id: openai-chat-completions-create
    resource: "/raw/openai-chat-completions-create.md"
  - id: kimi-models-overview
    resource: "/raw/kimi-models-overview.md"
  - id: kimi-reasoning-effort
    resource: "/raw/kimi-reasoning-effort.md"
generated: { by: "knowledge-compiler/antigravity", at: "2026-12-28T04:08:00Z" }
aliases: ["Dim 4 Adaptive+Effort", "output_config.effort", "reasoning_effort"]
x-kc-extends:
  - "/wiki/concepts/dim2-explicit-extended-thinking.md"
x-kc-complements:
  - "/wiki/concepts/dim6-prompt-caching-semantics.md"
---

# Dim 4: 自适应思维与 Effort 分级控制

## TL;DR
- **现代 Harness 默认请求体**：Claude Desktop / Claude Code 现代版本面向 4.6/5.x 系列发送 `thinking: {"type": "adaptive"}` 搭配 `output_config: {"effort": "..."}`（而非旧式 `budget_tokens`）。
- **五档标准力度**：Anthropic 定义 `low` / `medium` / `high` / `xhigh` / `max`（Opus 5.5 与 Haiku 5.5 默认 `medium`，其余多数默认 `high`）；OpenAI Responses API 另有 `none` 与 `minimal`，且同样受具体模型白名单限制。
- **路由命名空间分歧暴露器**：同一模型在第三方网关的不同路由名（如带前缀 vs. 裸模型名）往往在 `adaptive + effort` 这一维暴露出“一个 200、一个硬性 400”的隐藏后端差异。
- **缓存耦合约束**：修改顶层 `output_config.effort` 或 `reasoning.effort` 会重渲染系统提示词前缀，导致 Prompt Cache 失效。

## 协议定义与 Wire Format
- **Anthropic Wire Format**（[adaptive-thinking.md](../../raw/anthropic-adaptive-thinking.md)、[effort.md](../../raw/anthropic-effort.md)）：
  ```json
  {
    "model": "claude-opus-5-5",
    "max_tokens": 4096,
    "thinking": { "type": "adaptive" },
    "output_config": { "effort": "medium" }
  }
  ```
  - **关键交互规则**：`effort` 同时作用于文本回复、工具调用入参与思维链长度；在 `Claude Sonnet 5.5` 上还支持 `thinking: {"type": "between_tools"}`（仅 `low|medium|high` 有效，`xhigh|max` 报 400）。
  - **交错思维自动开启**：`adaptive` 模式下无需 `interleaved-thinking-2025-05-14` beta 头即可自动在工具调用间思考。
- **OpenAI Wire Format**（[openai-reasoning.md](../../raw/openai-reasoning.md)、[openai-chat-completions-create.md](../../raw/openai-chat-completions-create.md)）：
  - Responses API：`reasoning: {"effort": "low|medium|high|xhigh|max", "mode": "standard|pro"}`（部分模型支持 `none`/`minimal`）。
  - Chat Completions（`openai-chat`）：请求顶层扁平字段 `reasoning_effort`（全集 `none|minimal|low|medium|high|xhigh|max`）。需注意同一模型在 Responses 可接受 `max` 而在 Chat Completions 可能拒绝，且 Chat Completions 可能拒绝显式 `null`；若客户端擅自注入默认 `medium`，可能意外开启推理并触发 `temperature`/`top_p` 400 冲突。
- **跨厂商 `openai-chat` 扩展（Kimi K3 vs. K2）**（[kimi-models-overview.md](../../raw/kimi-models-overview.md)、[kimi-reasoning-effort.md](../../raw/kimi-reasoning-effort.md)）：
  - `kimi-k3` / `kimi-k3.1-pro` 支持顶层 `reasoning_effort: "low" | "high" | "max"`（默认 `"max"`）；`kimi-k3.2-flash` 支持 `"low" | "medium" | "high" | "xhigh" | "max"`（默认 `"max"`）；K3 系列均不支持旧式 `thinking` 对象，且会话中途切换 `reasoning_effort` 会破坏前缀缓存命中。
  - `kimi-k2.7-code` / `kimi-k2.6` 则不支持 `reasoning_effort`（沿用旧式 `thinking`）。

## 判定标准（真支持 / 静默降级 / 硬错误）
| 判定等级 | 观测特征 | 对 Harness 路由的意义 |
| :--- | :--- | :--- |
| **PASS（真支持）** | Anthropic 传 `adaptive` + `output_config.effort="high"` 或 `openai-chat` 传顶层 `reasoning_effort="high"` 返回 HTTP 200，且在流式/非流式下观测到推理块或 `reasoning_tokens > 0` | 可安全映射到现代主力槽位，直接承接桌面端与 CLI 默认力度请求 |
| **DEGRADED（透传但不生效）** | HTTP 200 但上游网关通过 `drop_params` 静默丢弃 `adaptive` / `output_config` / `reasoning_effort`，实际无推理产出或无力度响应 | 不会阻断客户端请求，但 `effort` 调优与自适应推理不生效 |
| **FAIL（硬性 400 不兼容）** | 上游直接返回 HTTP 400（拒绝 `adaptive`、`output_config.effort` 或 `reasoning_effort`） | 极高危：接入默认发送力度参数的现代 Harness 会立即报错，禁止映射至现代主力槽位 |

## 最小探针设计与边界反例
- **最小探针**：
  - Anthropic：发送 `thinking: {"type": "adaptive"}` 与 `output_config: {"effort": "high"}`；
  - `openai-chat`：发送顶层 `reasoning_effort: "high"`（不传 `temperature`/`top_p`/`n`），分别检验流式与非流式是否返回 HTTP 200 并观测到推理输出（可选对照 `none`/`low` 验证网关是否真正响应力度而非静默忽略）。
- **边界反例**：
  - *简单问答无思考块*：Anthropic 官方规范明确 `adaptive` 在简单问题上可以合法跳过 `thinking` 块，不能据此直接判失败。
  - *旧代模型 400*：Claude 4.5 及更早模型原生不支持 `adaptive`；Kimi K2 系列不支持 `reasoning_effort`；这类路由应区分代际而非误报故障。
  - *厂商私有 `thinking` 字段静默失效*：当聚合网关按标准 OpenAI 语义暴露 K3 模型时，传入 K2 风格 `thinking: {"type": "disabled"}` 可能返回 HTTP 200 却不生效，而标准 `reasoning_effort` 才具备跨网关可移植性。

## 关联知识节点
- **实体与信源**：[Anthropic Messages API](../entities/anthropic-messages-api.md) · [OpenAI API Protocols](../entities/openai-api-protocols.md) · [OpenAI Chat Completions API](../entities/openai-chat-completions-api.md) · [Anthropic Thinking 与 Effort 规范](../sources/anthropic-thinking-and-effort-spec.md) · [OpenAI 六维协议官方指南](../sources/openai-six-dim-protocol-guides.md) · [OpenAI Chat Completions 官方协议参考](../sources/openai-chat-completions-spec.md) · [Kimi OpenAI-Chat 推理与工具扩展规范](../sources/kimi-openai-chat-extensions-spec.md)
- **相邻维度**：[Dim 2: 显式扩展思维](dim2-explicit-extended-thinking.md) · [Dim 6: Prompt Caching 前缀缓存语义](dim6-prompt-caching-semantics.md)
- **全景综合**：[六维协议兼容性矩阵与 aigw probe 架构综合](../synthesis/six-dim-protocol-compatibility-matrix.md)
