---
title: "Dim 6: Prompt Caching 前缀缓存语义与真实命中验证"
type: concept
description: "六维协议探针第 6 维：区分不报错假缓存与真实前缀 KV-Cache 命中，覆盖 Anthropic cache_control、OpenAI Responses/Chat prompt_cache_options 与跨厂商隐式缓存网关判定。"
created: "2026-12-17"
updated: "2026-12-28"
tags:
  - protocol/prompt-caching
  - protocol/openai-chat
  - probe/dimension-6
  - depth/l2-operations
  - diataxis/explanation
status: stable
sources:
  - id: anthropic-prompt-caching
    resource: "/raw/anthropic-prompt-caching.md"
  - id: openai-prompt-caching
    resource: "/raw/openai-prompt-caching.md"
  - id: openai-chat-completions-create
    resource: "/raw/openai-chat-completions-create.md"
  - id: kimi-context-caching
    resource: "/raw/kimi-context-caching.md"
  - id: kimi-tool-choice
    resource: "/raw/kimi-tool-choice.md"
generated: { by: "knowledge-compiler/antigravity", at: "2026-12-28T04:08:00Z" }
aliases: ["Dim 6 Prompt Caching", "cache_control"]
x-kc-complements:
  - "/wiki/concepts/dim4-adaptive-thinking-and-effort.md"
---

# Dim 6: Prompt Caching 前缀缓存语义与真实命中验证

## TL;DR
- **核心原则：“不报错 ≠ 真命中”**：超过最小阈值之前，Anthropic 对 `cache_control` 静默跳过且不报错；不少企业网关也会直接吞掉该字段返回 HTTP 200，但第 2 轮 `cache_read_input_tokens` 仍为 `0`。
- **最小前缀长度门槛**：Anthropic 5.x 为 `512` tokens，4.8/Sonnet 5/4.6 为 `1,024`，Opus 4.7 为 `2,048`，Opus 4.6/Haiku 4.5 为 `4,096`；OpenAI GPT-5.6+ 为 `1,024` 可见输入 tokens。
- **双模式与兼容现实**：除官方“显式写缓存（`cache_creation_input_tokens > 0`）+ 读命中（`cache_read_input_tokens > 0`）”外，部分企业后端采用**隐式前缀 KV-Cache**（`cache_creation_input_tokens` 恒为 0，但第 2 轮 `cache_read_input_tokens > 0`）。
- **前缀排序与失效铁律**：Anthropic 严格按 `tools → system → messages` 构建前缀；改模型、改工具定义、或跨轮改变 `thinking`/`effort` 配置均会使下游断点失效。

## 协议定义与 Wire Format
- **Anthropic `cache_control`**（[anthropic-prompt-caching.md](../../raw/anthropic-prompt-caching.md)）：
  - **自动缓存**：顶层 `"cache_control": {"type": "ephemeral"}`（可选 `"ttl": "1h"`，默认 5 分钟；Bedrock `bedrock-runtime` 不支持顶层字段）。
  - **显式断点**：内容块级 `cache_control`，全请求最多 **4** 个断点槽位（自动缓存占 1 席），检索回溯窗口为 **20** 个块。
  - **Usage 口径**：`cache_creation_input_tokens` + `cache_read_input_tokens` + `input_tokens` = 总输入 Token。
- **OpenAI Responses 缓存机制**（[openai-prompt-caching.md](../../raw/openai-prompt-caching.md)）：
  - **GPT-5.6+**：支持 `prompt_cache_options: {"mode": "implicit|explicit", "ttl": "30m|12h"}` 与块级 `prompt_cache_breakpoint`；Usage 读取 `usage.input_tokens_details.cached_tokens`（以及 `cache_write_tokens`）。
  - **早期模型**：仅隐式间隔断点（如 2,048 tokens），建议传稳定 `prompt_cache_key`（每 key 约 ≤15 RPM）。
- **OpenAI Chat Completions (`openai-chat`) 缓存机制**（[openai-chat-completions-create.md](../../raw/openai-chat-completions-create.md)、[kimi-context-caching.md](../../raw/kimi-context-caching.md)、[kimi-tool-choice.md](../../raw/kimi-tool-choice.md)）：
  - **参数契约**：OpenAI GPT-5.6+ 支持 `prompt_cache_options: {"mode": "implicit|explicit", "ttl": "30m"}`（最多写 4 个断点、回溯 80 个断点）及 `prompt_cache_key`；Kimi Chat Completions 支持 `prompt_cache_options: {"mode": "implicit", "ttl": "5m|1h"}`（默认 `5m`，首次写入锁定 TTL，命中自动免费续期，且 `5m`/`1h` 互不互通）。
  - **Usage 口径差异**：Chat Completions 读取 `usage.prompt_tokens_details.cached_tokens` 与 `usage.prompt_tokens_details.cache_write_tokens`（与未缓存输入互斥，三者之和等于 `usage.prompt_tokens`）；流式场景必须携带 `stream_options: {"include_usage": true}` 才会在末帧返回缓存明细。
  - **失效边界**：会话中途切换 `reasoning_effort` 会破坏前缀缓存；但调整 `tool_choice` **不会破坏前缀缓存**。

## 判定标准（真支持 / 静默降级 / 硬错误）
| 判定等级 | 观测特征（连续两轮同前缀请求后） | 工程解读 |
| :--- | :--- | :--- |
| **PASS（显式完整缓存）** | 第 1 轮 `cache_creation_input_tokens > 0`（或 `cache_write_tokens > 0`），第 2 轮 `cache_read_input_tokens > 0`（或 `cached_tokens > 0`） | 完整遵循显式写+读缓存计费与语义 |
| **PASS（隐式 KV-Cache 命中）** | 第 1 轮写缓存字段为 `0`/缺省，但第 2 轮 `cache_read_input_tokens > 0` 或 `prompt_tokens_details.cached_tokens > 0`（且 `cached_tokens <= prompt_tokens`） | 后端启用了真实隐式前缀 KV-Cache 复用，实际可享受延迟与成本收益 |
| **DEGRADED（无实际命中）** | 两轮均 HTTP 200 且内容回忆准确，但第 2 轮缓存读取仍为 `0`（或实际 `prompt_tokens` 未达目标阈值） | 网关接受了请求但未观测到缓存复用，长程 Agent 成本与 TTFT 将显著升高 |
| **FAIL（硬错误）** | 请求因包含缓存控制字段直接返回 HTTP 400，或长前缀上下文回忆失败 / `cached_tokens > prompt_tokens` 计数矛盾 | 代理层必须剥离缓存控制字段或排查网关上下文截断与计费异常 |

## 最小探针设计与边界反例
- **最小探针（两轮大于阈值测试）**：
  1. 构造 ≥ `4,200` tokens 的固定无歧义系统提示词/长前缀（确保跨所有代际模型均达标；对 `openai-chat` 因不同分词器压缩率差异，建议额外叠加约 `25%` 字符冗余并以响应实测 `prompt_tokens >= target` 复核）；
  2. 连续发送两次相同前缀但不同简短结尾提问的请求（等待第 1 轮完成再发第 2 轮，同时断言两轮均精确回忆前缀中的随机哨兵码），检查第 2 轮 `cache_read_input_tokens > 0` 或 `prompt_tokens_details.cached_tokens > 0`。
- **边界反例**：
  - *短文本探针*：若前缀仅几百 tokens，在 4.6/4.7 模型或不足一整缓存块时即使真支持也会返回 `0`，属于探针构造缺陷而非网关故障。
  - *跨轮变 `effort`*：探针两轮之间若改动 `output_config.effort` / `reasoning_effort` 或 `tools`，会主动打碎前缀缓存。
  - *`openai-chat` 流式未开 `include_usage`*：若以流式测缓存却省略 `stream_options: {"include_usage": true}`，将完全拿不到 `prompt_tokens_details` 而误判为无命中。

## 关联知识节点
- **实体与信源**：[Anthropic Messages API](../entities/anthropic-messages-api.md) · [OpenAI API Protocols](../entities/openai-api-protocols.md) · [OpenAI Chat Completions API](../entities/openai-chat-completions-api.md) · [Anthropic Tool Use 与 Prompt Caching 规范](../sources/anthropic-tool-use-and-caching-spec.md) · [OpenAI 六维协议官方指南](../sources/openai-six-dim-protocol-guides.md) · [OpenAI Chat Completions 官方协议参考](../sources/openai-chat-completions-spec.md) · [Kimi OpenAI-Chat 推理与工具扩展规范](../sources/kimi-openai-chat-extensions-spec.md)
- **相邻维度**：[Dim 4: 自适应思维与 Effort 分级控制](dim4-adaptive-thinking-and-effort.md)
- **全景综合**：[六维协议兼容性矩阵与 aigw probe 架构综合](../synthesis/six-dim-protocol-compatibility-matrix.md)
