# 🧭 aigw-kit Open Knowledge Vault

> **面向 `aigw-kit`（通用企业 AI 网关效率工具）的开源知识卷 · Open Knowledge Format (OKF v0.3) / Knowledge Compiler**

本仓库作为 **`aigw-kit`** 的配套开源知识库，遵循 **OKF v0.3** 与 **Compiled LLM-Wiki** 范式构建。我们在正式编写 `aigw probe`、`aigw sync`、`aigw proxy`、`aigw harness` 代码之前，先将权威协议规范、网关透传架构与多 Harness 适配契约沉淀为可验证、可引用的结构化知识图谱。

---

## 🏛️ 五大知识支柱

1. **协议规范与六维兼容性矩阵（`aigw probe`）**：Anthropic `/v1/messages`（SSE、`thinking`、`signature`、`adaptive+effort`、`tool_use`、`cache_control`）与 OpenAI API 的权威规范及静默降级检测。
2. **模型发现与漂移治理（`aigw sync`）**：`/v1/models` 标准与命名空间漂移检测规则。
3. **原生协议透传与本地代理（`aigw proxy`）**：原生透传 vs. 跨协议转译边界、官方 Model ID 槽位映射与回环隔离规范。
4. **多 Agent Harness 适配规范（`aigw harness`）**：围绕 `Agent = Harness + LLM`，对齐 `Claude Code CLI`、`Claude Desktop`、`Codex` 等接入配置与校验规则。
5. **开源隐私与合规边界**：严格只收录公开权威文档与通用工程模式，**零私有域名、零密钥、零内网信息**。

---

## 🗂️ 快速导航入口

- 🎯 **[战略锚点与研究主线 (`purpose.md`)](purpose.md)**
- 📌 **[知识卷主索引 (`index.md`)](index.md)**
- 📂 **[Wiki 分层索引 (`wiki/index.md`)](wiki/index.md)**
- 📜 **[知识卷操作审计日志 (`log.md`)](log.md)**
- 📐 **[OKF v0.3 协议与编译规范 (`GEMINI.md`)](GEMINI.md)**
- 🔄 **[上游权威信源漂移清单 (`upstream-manifest.json`)](upstream-manifest.json)**
- 📈 **[Skill 演进与负向知识账本 (`wiki/skill-impact.md`)](wiki/skill-impact.md)**

---

## 📁 目录分层结构

```text
aigw-kit-vault/
├── raw/                # 不可变权威原始信源（官方协议文档、RFC、规范快照）
│   └── assets/         # 提取的图表与附件
├── wiki/               # LLM 编译维护的 OKF v0.3 知识图谱
│   ├── sources/        # 单信源精读摘要
│   ├── entities/       # 协议实体、网关组件与 Harness 档案
│   ├── concepts/       # 核心机制与架构模式
│   ├── patterns/       # 可复用工程不变量
│   └── synthesis/      # 跨信源兼容性矩阵与设计决策综述
├── bases/              # Obsidian 原生动态视图 (.base)
├── index.md            # OKF v0.3 主目录索引
├── purpose.md          # Layer 0 战略锚点
├── upstream-manifest.json # 上游权威信源版本与 SHA-256 漂移追踪清单
├── log.md              # 时序操作审计日志
└── GEMINI.md           # 知识卷 Schema 与编译协议
```
