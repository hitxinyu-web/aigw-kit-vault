---
title: "Vault Teleology & Strategic Anchors"
type: meta
created: "2026-12-17"
updated: "2026-12-17"
tags:
  - meta/teleology
  - aigw-kit/architecture
  - protocol/llm-gateway
  - agent/harness
status: stable
---

# 🎯 Vault Teleology & Strategic Anchors (`aigw-kit-vault`)

本文件作为 **`aigw-kit` 开源知识卷的 Layer 0 战略锚点（Strategic Anchor）**，指导后续 `/ingest`（权威协议与工程信源编译）、`/vault-query`（架构推演）与 Spec-Driven 开发，确保知识图谱直接服务于 `aigw-kit`（`probe` / `sync` / `proxy` / `harness`）的设计与实现。

> **核心信条**：`Agent = Harness + LLM`。不同企业 AI 网关在协议字段、缓存机制、推理块语义与模型命名上的差异，必须在进入 Harness 前被白盒探测与归一化。

---

## 🏛 五大技术支柱（`aigw-kit` 知识坐标）

1. **协议规范与六维兼容性矩阵（支撑 `aigw probe`）**：
   - 收录 Anthropic Messages API（`POST /v1/messages`、SSE 流式事件状态机、`thinking.type="enabled"`、`signature` 多轮回传、`thinking.type="adaptive"` + `output_config.effort`、`tool_use` / `tool_result`、`cache_control` 前缀缓存）与 OpenAI Chat / Responses API 的权威官方规范。
   - 沉淀企业网关常见隐性故障模式（如 HTTP 200 但静默吞掉 `thinking` 块、`cache_read_input_tokens=0` 伪缓存命中、同名模型不同路由前缀的 `400` 分歧），凝练为最小正交探针（Minimal Orthogonal Probe）规范。
2. **网关模型发现与漂移治理（支撑 `aigw sync`）**：
   - 梳理 `/v1/models` 标准 Schema 与常见厂商扩展字段，定义模型新增、下线、命名空间前缀漂移的自动化 Diff 规则，并对齐公开基准能力画像与档位路由基线。
3. **原生协议透传与本地代理架构（支撑 `aigw proxy`）**：
   - 对比“原生协议透传（Native Pass-Through）”与“跨协议转译（如 `Anthropic → OpenAI → Anthropic`）”的语义保真度边界，沉淀官方 Model ID 槽位映射、客户端黑名单规避与本地回环代理（如 LiteLLM）安全隔离规范。
4. **多 Agent Harness 适配规范（支撑 `aigw harness`）**：
   - 覆盖 `Claude Code CLI`、`Claude Desktop`、`OpenAI Codex` 等主流 Harness 的网关接入契约：环境变量、配置文件结构、客户端 `model-catalog` 强校验规则，以及主模型与后台轻量/Subagent 槽位路由机制。
5. **开源隐私边界与 Spec-Driven 验证**：
   - 本知识卷为**纯开源公开知识库**，仅收录官方权威文档、开源仓库规范、RFC 与脱敏通用工程模式；**严禁**写入任何企业私有域名、内网地址、API Key 或真实生产凭证。

---

## 🔬 Open Investigative Theses（待攻关研究主线）

- **Thesis 1（六维正交最小探针集）**：能否在 6–8 次轻量请求、极低 Token 消耗内，零误报地区分网关的“真支持”、“HTTP 200 静默降级”与“参数级硬性 400”？
- **Thesis 2（原生透传 vs. 跨协议转译的不可逆损毁面）**：当企业网关同时暴露 `/v1/messages` 与 `/v1/chat/completions` 时，哪些扩展语义（`signature`、`adaptive+effort`、`cache_control`）在跨协议转译中不可恢复，应作为 `aigw proxy` 的强制路由判定依据？
- **Thesis 3（能力画像驱动的 Harness 声明式投影）**：如何将 `aigw probe` 产出的模型能力矩阵（JSON/YAML Capability Manifest）无痛投影为不同 Harness（`Claude Code CLI`、`Claude Desktop`、`Codex`）的可用配置与降级兜底策略？

---

## 📥 首批计划抓取的权威信源清单（`raw/` 待入库）

1. Anthropic Messages API 官方参考（Streaming SSE Events、Extended Thinking & Signatures、Adaptive Thinking & Effort、Tool Use、Prompt Caching）
2. OpenAI API 官方参考（Chat Completions / Responses API、Models Endpoint、Function Calling、Reasoning 参数）
3. LiteLLM 官方文档（Anthropic Pass-Through 路由、Config YAML Schema、本地回环与离线 Cost Map 陷阱）
4. 主流 Agent Harness 官方接入文档（Claude Code CLI 环境变量与网关配置、Codex CLI Provider 配置规范）
