---
okf_version: "0.3"
title: "aigw-kit Open Knowledge Vault Index"
description: "Open-source OKF v0.3 knowledge vault covering LLM gateway protocols, compatibility probing, local pass-through proxies, and Agent Harness integration for aigw-kit."
---

# 🗂️ aigw-kit Knowledge Vault Index

Welcome to the **`aigw-kit` Open Knowledge Vault** (OKF v0.3). This index provides a progressive-disclosure directory of authoritative protocol specs, entity dossiers, architectural concepts, and cross-cutting syntheses supporting `aigw-kit` (`probe` / `sync` / `proxy` / `harness`).

---

## 📥 Ingested Sources (`wiki/sources/`)

| Source | Type | Summary |
| :--- | :--- | :--- |
| [Anthropic Messages 与 Streaming 规范](wiki/sources/anthropic-messages-and-streaming-spec.md) | `source-summary` | `/v1/messages` 请求头、采样参数禁用、四段式 SSE 状态机与 4 类 delta 格式。 |
| [Anthropic Extended/Adaptive Thinking 与 Effort 规范](wiki/sources/anthropic-thinking-and-effort-spec.md) | `source-summary` | 手动 `enabled` 废弃边界、`adaptive` 可选性、`effort` 五档位与缓存交互规则。 |
| [Anthropic Tool Use 与 Prompt Caching 规范](wiki/sources/anthropic-tool-use-and-caching-spec.md) | `source-summary` | `tool_use` / `tool_result` 循环、`cache_control` 断点层级、512–4096 token 阈值与 usage 核算。 |
| [OpenAI 六维协议官方指南](wiki/sources/openai-six-dim-protocol-guides.md) | `source-summary` | Responses API 语义流事件、`reasoning.effort`/`encrypted_content`、Strict 函数调用与缓存差异。 |
| [OpenAI Chat Completions 官方协议参考](wiki/sources/openai-chat-completions-spec.md) | `source-summary` | `/v1/chat/completions` `stream_options.include_usage` 空 choices 尾帧、`max_completion_tokens`、`reasoning_effort`、`tool_choice` 与前缀缓存。 |
| [Kimi OpenAI-Chat 推理与工具扩展规范](wiki/sources/kimi-openai-chat-extensions-spec.md) | `source-summary` | 思考模型 `reasoning_content`、Preserved Thinking 回传、K3 `reasoning_effort`、思考与指定函数 `tool_choice` 400 互斥及 `5m`/`1h` 上下文缓存。 |

---

## 🏢 Entity Dossiers (`wiki/entities/`)

| Entity | Domain / Category | Key Description |
| :--- | :--- | :--- |
| [Anthropic Messages API](wiki/entities/anthropic-messages-api.md) | `entity/protocol` | Anthropic 原生对话与推理协议（`POST /v1/messages`），原生承载六维扩展特性。 |
| [OpenAI API Protocols](wiki/entities/openai-api-protocols.md) | `entity/protocol` | OpenAI Responses API（`POST /v1/responses`）与 Chat Completions 协议实体及校验边界。 |
| [OpenAI Chat Completions API](wiki/entities/openai-chat-completions-api.md) | `entity/protocol` | 跨厂商 `POST /v1/chat/completions`（`openai-chat`）底座与推理扩展契约及兼容边界。 |

---

## 💡 Core Concepts & Architectures (`wiki/concepts/`)

| Concept | Domain | Key Architecture / Thesis |
| :--- | :--- | :--- |
| [Dim 1: SSE 流式状态机与事件完整性](wiki/concepts/dim1-sse-streaming-state-machine.md) | `protocol/sse` | 对比 Anthropic 四段式事件流与 OpenAI 语义流，拦截假流式与流内错误。 |
| [Dim 2: 显式扩展思维（thinking.type=enabled）](wiki/concepts/dim2-explicit-extended-thinking.md) | `protocol/thinking` | 传统固定预算模式约束（`>=1024`、`< max_tokens`）、静默吞没与 4.7+/5.x 拒绝边界。 |
| [Dim 3: Thinking 签名校验与多轮无损回传](wiki/concepts/dim3-thinking-signature-roundtrip.md) | `protocol/passthrough` | `signature_delta` / `encrypted_content` 完整性契约与第三方网关无签名容忍度探测。 |
| [Dim 4: 自适应思维与 Effort 分级控制](wiki/concepts/dim4-adaptive-thinking-and-effort.md) | `protocol/effort` | `adaptive + output_config.effort` 现代协议契约与路由前缀分歧暴露探针。 |
| [Dim 5: 多轮 Tool Use 工具循环](wiki/concepts/dim5-multi-turn-tool-use-loop.md) | `protocol/tool-use` | `tool_use → tool_result` / `function_call_output` 两轮闭环验证与 Harness 准入门禁。 |
| [Dim 6: Prompt Caching 前缀缓存语义](wiki/concepts/dim6-prompt-caching-semantics.md) | `protocol/prompt-caching` | 区分假 200 与真实 `cache_read`（显式写+读 vs. 隐式 KV-Cache），规避阈值静默跳过。 |

---

## 🔬 Compound Synthesis & Cross-Cutting Analyses (`wiki/synthesis/`)

| Synthesis Document | Focus Areas | Key Findings |
| :--- | :--- | :--- |
| [六维协议兼容性矩阵与 aigw probe 架构映射](wiki/synthesis/six-dim-protocol-compatibility-matrix.md) | `aigw-kit/probe` | 确立 Anthropic `/v1/messages` × OpenAI `/v1/responses` × `openai-chat` 三协议六维矩阵、三态契约与向 `probe`/`proxy`/`harness` 映射。 |

---

## 🛠️ Evolution & Operations Ledgers (`wiki/`)

| Ledger | Category | Purpose |
| :--- | :--- | :--- |
| [Vault Teleology & Strategic Anchors](purpose.md) | `meta/teleology` | Active engagements, architectural pillars, and open theses. |
| [Wiki Directory Index](wiki/index.md) | `meta/index` | Frontmatter-free OKF v0.3 §8 progressive-disclosure index for `wiki/`. |
| [Skill Impact & Evolution Ledger](wiki/skill-impact.md) | `skill-evolution/ledger` | Tracks WikiSkill evolution proposals and validation outcomes. |
| [Vault Schema & Compiler Protocol](GEMINI.md) | `meta/schema` | OKF v0.3 frontmatter rules, linking invariants, and directory architecture. |
| [Vault Activity Log](log.md) | `meta/audit` | Chronological log of ingest, query, correction, and lint runs. |
