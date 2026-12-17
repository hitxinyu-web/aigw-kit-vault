---
title: "Dim 3: Thinking 签名校验与多轮无损回传"
type: concept
description: "六维协议探针第 3 维：验证 thinking 块的加密 signature 生成、流式 signature_delta 发射以及多轮回传时的网关容忍度与完整性规则。"
created: "2026-12-17"
updated: "2026-12-17"
tags:
  - protocol/thinking
  - protocol/passthrough
  - probe/dimension-3
  - depth/l2-operations
  - diataxis/explanation
status: stable
sources:
  - id: anthropic-streaming
    resource: "/raw/anthropic-streaming.md"
  - id: anthropic-adaptive-thinking
    resource: "/raw/anthropic-adaptive-thinking.md"
  - id: anthropic-extended-thinking
    resource: "/raw/anthropic-extended-thinking.md"
  - id: openai-reasoning
    resource: "/raw/openai-reasoning.md"
generated: { by: "knowledge-compiler/antigravity", at: "2026-12-17T06:52:00Z" }
aliases: ["Dim 3 Signature Roundtrip", "encrypted_content"]
x-kc-corroborates:
  - "/wiki/concepts/dim2-explicit-extended-thinking.md"
  - "/wiki/concepts/dim5-multi-turn-tool-use-loop.md"
---

# Dim 3: Thinking 签名校验与多轮无损回传

## TL;DR
- **官方完整性契约**：Anthropic 在每次流式 `thinking` 块结束前发送 `signature_delta` 校验完整性；在多轮（尤其是工具循环）中，必须将完整的 `thinking` 块（含 `signature`）及 `redacted_thinking` **原封不动**传回。
- **跨协议转译杀手**：若代理走 `Anthropic → OpenAI → Anthropic` 转译，`signature` 字段极易被剥离或篡改，导致下一轮多轮工具调用被严格校验方直接拒绝。
- **第三方网关的混合现实**：许多第三方兼容网关能返回 `thinking` 文本但不生成 `signature`；有的允许客户端无签名回传，有的则在回传缺签名/空签名时报错 `400`。
- **OpenAI 对应机制**：OpenAI Responses API 在 `store: false` 或 ZDR 无状态模式下通过推理项上的 `encrypted_content` 字段完成等价的多轮上下文延续。

## 协议定义与 Wire Format
- **Anthropic 签名块结构**（[streaming.md](../../raw/anthropic-streaming.md)）：
  - `content_block_start`: `{"type": "thinking", "thinking": "", "signature": ""}`
  - `content_block_delta`: 若干 `thinking_delta`，紧接在 `content_block_stop` 前发出 `{"type": "signature_delta", "signature": "..."}`。
  - 注：当设置 `display: "omitted"` 时，仍会开块并发送空 `thinking_delta` + 单条 `signature_delta` 后关块。
- **多轮 Turn Structure 差异**（[adaptive-thinking.md](../../raw/anthropic-adaptive-thinking.md)、[extended-thinking.md](../../raw/anthropic-extended-thinking.md)）：
  - 手动模式强制要求启用思考请求中的最终 assistant 轮次必须以 `thinking` 块开头；自适应模式取消该约束，但仍要求**已存在的 `thinking` 块必须未经修改地回传**。
- **OpenAI 无状态等价字段**（[openai-reasoning.md](../../raw/openai-reasoning.md)）：在 `store: false` / ZDR 下，响应 `output` 中的推理项默认包含 `encrypted_content`，下一轮需随历史一并回传。

## 判定标准（真支持 / 静默降级 / 硬错误）
| 判定等级 | 观测特征 | 工程解读 |
| :--- | :--- | :--- |
| **PASS（完整签名与回传）** | 响应返回非空 `signature`（流式见 `signature_delta`），且将该完整 `thinking` 块回传至第 2 轮返回 HTTP 200 | 完美兼容 Anthropic 原生客户端及严格的多轮/工具 Harness |
| **DEGRADED（无签名但多轮可通）** | 响应输出了 `thinking` 文本但无 `signature`（或为空），将原样块回传至第 2 轮仍返回 HTTP 200 | 走原生透传可正常驱动大多数工具循环，但若客户端做本地签名校验需注意适配 |
| **FAIL（签名损坏或回传报错）** | 第 2 轮原样回传 `thinking` 块（或剥离后）触发 HTTP 400 / 校验失败 | 无法稳定承载带思考的多轮 Agent 循环，代理层必须识别并做特定清洗策略 |

## 最小探针设计与边界反例
- **最小探针（两轮闭合）**：
  1. 第 1 轮触发思考输出，检查是否收到非空 `signature`（及流式 `signature_delta`）；
  2. 第 2 轮将第 1 轮完整的 assistant `content`（一字不改）作为历史消息追加新 user 问题发出，检验多轮回传是否返回 HTTP 200。
- **边界反例**：如果第 1 轮因模型未触发思考而无 `thinking` 块，则 Dim 3 应标记为“跳过/依赖前置思考触发”，不能误报签名缺失。

## 关联知识节点
- **实体与信源**：[Anthropic Messages API](../entities/anthropic-messages-api.md) · [OpenAI API Protocols](../entities/openai-api-protocols.md) · [Anthropic Messages 与 Streaming 规范](../sources/anthropic-messages-and-streaming-spec.md) · [Anthropic Thinking 与 Effort 规范](../sources/anthropic-thinking-and-effort-spec.md)
- **相邻维度**：[Dim 1: SSE 流式状态机](dim1-sse-streaming-state-machine.md) · [Dim 2: 显式扩展思维](dim2-explicit-extended-thinking.md) · [Dim 5: 多轮 Tool Use 工具循环](dim5-multi-turn-tool-use-loop.md)
- **全景综合**：[六维协议兼容性矩阵与 aigw probe 架构综合](../synthesis/six-dim-protocol-compatibility-matrix.md)
