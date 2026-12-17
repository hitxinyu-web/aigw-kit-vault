---
title: "Source Summary: Anthropic Tool Use 与 Prompt Caching 规范"
type: source-summary
description: "提炼自 Anthropic 官方 how-tool-use-works.md 与 prompt-caching.md，覆盖客户端/服务端工具循环、cache_control 模式、最小 token 阈值与缓存层序。"
created: "2026-12-17"
updated: "2026-12-17"
tags:
  - source/anthropic
  - protocol/tool-use
  - protocol/prompt-caching
  - depth/l2-operations
  - diataxis/reference
status: stable
sources:
  - id: anthropic-tool-use
    resource: "/raw/anthropic-tool-use.md"
  - id: anthropic-prompt-caching
    resource: "/raw/anthropic-prompt-caching.md"
generated: { by: "knowledge-compiler/antigravity", at: "2026-12-17T06:50:00Z" }
aliases: []
x-kc-corroborates:
  - "/wiki/concepts/dim5-multi-turn-tool-use-loop.md"
  - "/wiki/concepts/dim6-prompt-caching-semantics.md"
---

# Source Summary: Anthropic Tool Use 与 Prompt Caching 规范

## TL;DR
- **客户端工具循环契约**：循环以 `stop_reason == "tool_use"` 驱动——模型输出 `tool_use` 块，应用执行后将完整 assistant 回复连同包含 `tool_result` 块的 user 消息回传，直至遇到 `end_turn` 等终止状态（服务端工具长循环超上限则返回 `pause_turn`）。
- **缓存层级严格固定**：前缀按 `tools → system → messages` 顺序建立，任何上层变更都会使该层及所有下层断点失效；最多支持 **4** 个断点槽位（自动缓存会占用其中 1 个）。
- **静默跳过未达阈值前缀**：5.x 系列最小可缓存长度为 `512` tokens（4.8/Sonnet 5/4.6 为 `1024`，Opus 4.7 为 `2048`，Haiku 4.5/Opus 4.6 为 `4096`）；不足阈值时不报错，仅表现为 `cache_creation_input_tokens == 0` 且 `cache_read_input_tokens == 0`。
- **命中观测公式**：`total_input_tokens = cache_read_input_tokens + cache_creation_input_tokens + input_tokens`；5 分钟默认 TTL 写价为 1.25×，1 小时 TTL（`"ttl": "1h"`）写价为 2×，读取为 0.1×。

## 权威条款与 Wire Format 摘录
- **Tool Use 执行面三分法**（[anthropic-tool-use.md](../../raw/anthropic-tool-use.md)）：
  - 用户自定义工具（客户端执行）、Anthropic 预训练 Schema 工具（`memory`/`bash`/`text_editor`/`computer`/`browser`，客户端执行）、服务端工具（`web_search`/`web_fetch`/`code_execution`/`tool_search`，返回 `server_tool_use`）。
- **Prompt Caching 断点机制**（[anthropic-prompt-caching.md](../../raw/anthropic-prompt-caching.md)）：
  - **自动缓存**：请求顶层设置 `"cache_control": {"type": "ephemeral"}`（可选 `"ttl": "1h"`），系统自动将断点前移至最后一个可缓存块（Amazon Bedrock `bedrock-runtime` 不支持顶层字段，会返回 400）。
  - **显式断点**：在内容块内放 `cache_control`，与自动缓存混用时若总断点数 > 4 或同块 TTL 冲突则返回 HTTP 400。
  - **Usage 分解**：`usage.cache_creation.ephemeral_5m_input_tokens` 与 `ephemeral_1h_input_tokens` 之和等于 `cache_creation_input_tokens`。

## 版本快照与上游漂移线索
- **最小缓存门槛持续下探**：5.x 系列已将最小可缓存前缀从 4.5/4.6 的 `4,096`/`1,024` tokens 降至 **`512` tokens**。
- **自动缓存普及**：从早期必须手动打块级 `cache_control`，演进为支持顶层单字段自动前移断点（同时保留 20-block 回溯查找窗口）。

## 对 aigw-kit 的实现约束
- `aigw probe` 测试 **Dim 6（Prompt Caching）** 时，系统提示词必须填充至少 **2,048–4,100 tokens**（兼顾不同模型阈值），并执行连续两轮请求：**只看 HTTP 200 无效，必须校验第 2 轮 `cache_read_input_tokens > 0`**，才能区分“真缓存命中”与“参数被网关吞掉/忽略的伪支持”。
- 部分企业网关采用隐式前缀 KV-Cache（`cache_creation_input_tokens` 恒为 0，但第 2 轮 `cache_read_input_tokens > 0`），探针判定逻辑应以**第 2 轮 `cache_read_input_tokens > 0`** 作为核心通过标准。

## 关联知识节点
- **关联实体**：[Anthropic Messages API](../entities/anthropic-messages-api.md)
- **核心概念**：[Dim 5: 多轮 Tool Use 工具循环](../concepts/dim5-multi-turn-tool-use-loop.md) · [Dim 6: Prompt Caching 前缀缓存语义](../concepts/dim6-prompt-caching-semantics.md)
- **全景综合**：[六维协议兼容性矩阵与 aigw probe 架构综合](../synthesis/six-dim-protocol-compatibility-matrix.md)
