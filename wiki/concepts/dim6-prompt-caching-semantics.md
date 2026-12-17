---
title: "Dim 6: Prompt Caching 前缀缓存语义与真实命中验证"
type: concept
description: "六维协议探针第 6 维：区分不报错假缓存与真实前缀 KV-Cache 命中，覆盖 Anthropic cache_control、OpenAI prompt_cache_options 与隐式缓存网关判定。"
created: "2026-12-17"
updated: "2026-12-17"
tags:
  - protocol/prompt-caching
  - probe/dimension-6
  - depth/l2-operations
  - diataxis/explanation
status: stable
sources:
  - id: anthropic-prompt-caching
    resource: "/raw/anthropic-prompt-caching.md"
  - id: openai-prompt-caching
    resource: "/raw/openai-prompt-caching.md"
generated: { by: "knowledge-compiler/antigravity", at: "2026-12-17T06:52:00Z" }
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
- **OpenAI 缓存机制**（[openai-prompt-caching.md](../../raw/openai-prompt-caching.md)）：
  - **GPT-5.6+**：支持 `prompt_cache_options: {"mode": "implicit|explicit", "ttl": "30m|12h"}` 与块级 `prompt_cache_breakpoint`；Usage 读取 `usage.input_tokens_details.cached_tokens`（以及 `cache_write_tokens`）。
  - **早期模型**：仅隐式间隔断点（如 2,048 tokens），建议传稳定 `prompt_cache_key`（每 key 约 ≤15 RPM）。

## 判定标准（真支持 / 静默降级 / 硬错误）
| 判定等级 | 观测特征（连续两轮同前缀请求后） | 工程解读 |
| :--- | :--- | :--- |
| **PASS（显式完整缓存）** | 第 1 轮 `cache_creation_input_tokens > 0`，第 2 轮 `cache_read_input_tokens > 0` | 完整遵循 Anthropic 显式写+读缓存计费与语义 |
| **PASS（隐式 KV-Cache 命中）** | 第 1 轮 `cache_creation_input_tokens == 0`，但第 2 轮 `cache_read_input_tokens > 0`（或 OpenAI `cached_tokens > 0`） | 后端启用了真实隐式前缀 KV-Cache 复用，实际可享受延迟与成本收益 |
| **DEGRADED（无实际命中）** | 两轮均 HTTP 200，但第 2 轮 `cache_read_input_tokens == 0`（且确定已超 4,096 tokens） | 网关接受了 `cache_control` 参数但未产生缓存复用，长程 Agent 成本与 TTFT 将显著升高 |
| **FAIL（硬错误）** | 请求因包含 `cache_control` / `ttl` 字段直接返回 HTTP 400 | 代理层必须剥离缓存控制字段（如 `drop_params`）才可调用该路由 |

## 最小探针设计与边界反例
- **最小探针（两轮大于阈值测试）**：
  1. 构造 ≥ `4,200` tokens 的固定无歧义系统提示词（确保跨所有代际模型均达标，避免低于 `4,096` 被静默跳过造成假阴性），并附加 `cache_control: {"type": "ephemeral"}`；
  2. 连续发送两次相同前缀但不同简短结尾提问的请求（等待第 1 轮响应完成再发第 2 轮，满足并发前置规则），检查第 2 轮 `cache_read_input_tokens > 0`。
- **边界反例**：
  - *短文本探针*：若系统提示词仅几百 tokens，在 4.6/4.7 模型上即使真支持也会返回 `0`，属于探针构造缺陷而非网关故障。
  - *跨轮变 `effort`*：探针两轮之间若改动 `output_config.effort` 或 `tools`，会主动打碎前缀缓存。

## 关联知识节点
- **实体与信源**：[Anthropic Messages API](../entities/anthropic-messages-api.md) · [OpenAI API Protocols](../entities/openai-api-protocols.md) · [Anthropic Tool Use 与 Prompt Caching 规范](../sources/anthropic-tool-use-and-caching-spec.md) · [OpenAI 六维协议官方指南](../sources/openai-six-dim-protocol-guides.md)
- **相邻维度**：[Dim 4: 自适应思维与 Effort 分级控制](dim4-adaptive-thinking-and-effort.md)
- **全景综合**：[六维协议兼容性矩阵与 aigw probe 架构综合](../synthesis/six-dim-protocol-compatibility-matrix.md)
