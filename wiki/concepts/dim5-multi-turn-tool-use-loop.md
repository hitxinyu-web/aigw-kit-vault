---
title: "Dim 5: 多轮 Tool Use 工具循环"
type: concept
description: "六维协议探针第 5 维：验证客户端工具定义、stop_reason=tool_use 触发、tool_result / function_call_output 多轮闭环与并行/严格模式约束。"
created: "2026-12-17"
updated: "2026-12-17"
tags:
  - protocol/tool-use
  - probe/dimension-5
  - depth/l2-operations
  - diataxis/explanation
status: stable
sources:
  - id: anthropic-tool-use
    resource: "/raw/anthropic-tool-use.md"
  - id: openai-function-calling
    resource: "/raw/openai-function-calling.md"
generated: { by: "knowledge-compiler/antigravity", at: "2026-12-17T06:52:00Z" }
aliases: ["Dim 5 Tool Use Loop", "Function Calling"]
x-kc-corroborates:
  - "/wiki/concepts/dim3-thinking-signature-roundtrip.md"
x-kc-complements:
  - "/wiki/concepts/dim1-sse-streaming-state-machine.md"
---

# Dim 5: 多轮 Tool Use 工具循环

## TL;DR
- **Agent Harness 的生死线**：没有可靠的 `tool_use → tool_result` 多轮闭环，任何路由都无法驱动 `Claude Code`、`Claude Desktop` 或 `Codex`。
- **Anthropic 与 OpenAI 契约对照**：Anthropic 以 `stop_reason == "tool_use"` + `tool_use.id` / `tool_result.tool_use_id` 配对；OpenAI Responses API 以 `type: "function_call"` + `call_id` / `function_call_output.call_id` 配对。
- **常见网关陷阱**：单轮能吐出工具 JSON（甚至只是文本里输出伪 JSON），但第 2 轮把 `tool_result` 回传后网关校验失败、忽略结果或重复死循环调用工具。
- **思考与工具联动约束**：在带推理的回合中，第 2 轮回传必须完整保留第 1 轮的思考块/加密推理项（联动 [Dim 3](dim3-thinking-signature-roundtrip.md)）。

## 协议定义与 Wire Format
- **Anthropic 两轮契约**（[anthropic-tool-use.md](../../raw/anthropic-tool-use.md)）：
  - Round 1：请求携带 `tools` 数组；模型返回 `stop_reason: "tool_use"` 及含 `id`、`name`、`input` 的 `tool_use` 块。
  - Round 2：历史追加完整 assistant `content` 与 `role: "user"` 消息中的 `{"type": "tool_result", "tool_use_id": "<id>", "content": "..."}`；模型整合结果输出 `stop_reason: "end_turn"`。
- **OpenAI Responses 两轮契约**（[openai-function-calling.md](../../raw/openai-function-calling.md)）：
  - Round 1：请求携带 `tools`（推荐 `strict: true` + `additionalProperties: false`）；模型在 `response.output` 中输出 `type: "function_call"`（含 `call_id`、`name`、`arguments` JSON 字符串）。
  - Round 2：将 `response.output` 拼入 `input`，并追加 `{"type": "function_call_output", "call_id": "<call_id>", "output": "..."}`。

## 判定标准（真支持 / 静默降级 / 硬错误）
| 判定等级 | 观测特征 | 工程解读 |
| :--- | :--- | :--- |
| **PASS（两轮闭环完整）** | 第 1 轮正确触发 `tool_use`（含合法 `id` 与结构化参数）；第 2 轮回传 `tool_result` 后成功收敛为 `end_turn` 并准确引用工具返回值 | 具备接入生产级 Agent Harness 的最低合格线 |
| **DEGRADED（格式退化或循环不稳定）** | 未触发结构化 `tool_use` 而在文本中吐出 JSON/XML，或第 2 轮忽略 `tool_result` 重复要求调用 | 不适合直接挂载自动化工具代理，极易卡死循环 |
| **FAIL（硬错误）** | 请求携带 `tools` 或第 2 轮回传 `tool_result` 时返回 HTTP 4xx/5xx | 仅可作为纯文本对话模型，禁止纳入编码/Agent 路由池 |

## 最小探针设计与边界反例
- **最小探针**：注册一个确定性虚构工具（如 `get_probe_token(city)`，返回约定哨兵值 `PROBE_OK_42`），第 1 轮询问该城市结果，第 2 轮回传 `PROBE_OK_42` 并断言最终文本包含 `PROBE_OK_42` 且 `stop_reason == "end_turn"`。
- **边界反例**：
  - *并行工具调用未闭环*：若模型一次吐出 2 个 `tool_use` 块，第 2 轮必须同时返回 2 个对应的 `tool_result`，否则官方协议直接报 400。
  - *OpenAI Chat Completions 限制*：部分推理旗舰（如 GPT-6 Astra / GPT-6.1 Sol）在 Chat Completions 端点不支持函数调用，必须探测 `/v1/responses`。

## 关联知识节点
- **实体与信源**：[Anthropic Messages API](../entities/anthropic-messages-api.md) · [OpenAI API Protocols](../entities/openai-api-protocols.md) · [Anthropic Tool Use 与 Prompt Caching 规范](../sources/anthropic-tool-use-and-caching-spec.md) · [OpenAI 六维协议官方指南](../sources/openai-six-dim-protocol-guides.md)
- **相邻维度**：[Dim 1: SSE 流式状态机](dim1-sse-streaming-state-machine.md) · [Dim 3: Thinking 签名校验与多轮无损回传](dim3-thinking-signature-roundtrip.md)
- **全景综合**：[六维协议兼容性矩阵与 aigw probe 架构综合](../synthesis/six-dim-protocol-compatibility-matrix.md)
