---
title: "Dim 4: 自适应思维与 Effort 分级控制"
type: concept
description: "六维协议探针第 4 维：规范 Anthropic thinking.type=adaptive + output_config.effort 与 OpenAI reasoning.effort 跨代际兼容判定。"
created: "2026-12-17"
updated: "2026-12-17"
tags:
  - protocol/adaptive-thinking
  - protocol/effort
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
generated: { by: "knowledge-compiler/antigravity", at: "2026-12-17T06:52:00Z" }
aliases: ["Dim 4 Adaptive+Effort", "output_config.effort"]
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
- **OpenAI Wire Format**（[openai-reasoning.md](../../raw/openai-reasoning.md)）：
  - Responses API：`reasoning: {"effort": "low|medium|high|xhigh|max", "mode": "standard|pro"}`（部分模型支持 `none`/`minimal`）；Chat Completions：`reasoning_effort`。

## 判定标准（真支持 / 静默降级 / 硬错误）
| 判定等级 | 观测特征 | 对 Harness 路由的意义 |
| :--- | :--- | :--- |
| **PASS（真支持）** | 传入 `thinking: {"type": "adaptive"}` + `output_config: {"effort": "high"}` 返回 HTTP 200，且在复杂提示下可观测到推理块/Token 或明确的力度响应 | 可安全映射到 Claude 现代旗舰槽位，直接承接桌面端与 CLI 默认请求 |
| **DEGRADED（透传但不生效）** | HTTP 200 但上游网关通过 `drop_params` 静默丢弃 `adaptive` / `output_config`，实际按无思考直答 | 不会阻断客户端请求，但 `effort` 调优与自适应推理不生效 |
| **FAIL（硬性 400 不兼容）** | 上游直接返回 HTTP 400（拒绝 `adaptive` 字段或 `output_config.effort`） | 极高危：接入 Claude Desktop 6.x 等现代 Harness 会立即报错，禁止将该路由映射至现代主力槽位 |

## 最小探针设计与边界反例
- **最小探针**：发送 `thinking: {"type": "adaptive"}` 与 `output_config: {"effort": "high"}`（可选对比 `low` vs `high` 的 `thinking_tokens` 差异以区分“真支持”与“参数被吞”）。
- **边界反例**：
  - *简单问答无思考块*：官方规范明确 `adaptive` 在简单问题上可以合法跳过 `thinking` 块，不能据此直接判失败。
  - *旧代模型 400*：Claude 4.5 及更早模型原生不支持 `adaptive`（官方即返回 400），这类路由应走 Dim 2。

## 关联知识节点
- **实体与信源**：[Anthropic Messages API](../entities/anthropic-messages-api.md) · [OpenAI API Protocols](../entities/openai-api-protocols.md) · [Anthropic Thinking 与 Effort 规范](../sources/anthropic-thinking-and-effort-spec.md) · [OpenAI 六维协议官方指南](../sources/openai-six-dim-protocol-guides.md)
- **相邻维度**：[Dim 2: 显式扩展思维](dim2-explicit-extended-thinking.md) · [Dim 6: Prompt Caching 前缀缓存语义](dim6-prompt-caching-semantics.md)
- **全景综合**：[六维协议兼容性矩阵与 aigw probe 架构综合](../synthesis/six-dim-protocol-compatibility-matrix.md)
