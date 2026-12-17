# Vault Schema & Knowledge Compiler Protocol (GEMINI.md)

Welcome to the **Knowledge Compiler** vault. This repository is maintained collaboratively where **Obsidian is the IDE, the LLM is the maintenance programmer, and the markdown wiki is the persistent codebase**.

This vault follows the open standard defined by the **Open Knowledge Format (OKF v0.3)** and Andrej Karpathy's compiled LLM-wiki paradigm.

---

## 🏛 Architecture & Layering

1. **`raw/` (Raw Sources)**:
   - Immutable source materials (clipped web articles, papers, transcripts, PDFs, raw notes).
   - The LLM reads from these files as the source of truth, but **never modifies them**.
   - `raw/assets/`: Downloaded local images, diagrams, and attachments.

2. **`wiki/` (Persistent Knowledge Base)**:
   - Structured, interlinked markdown pages completely maintained by the LLM.
   - `wiki/sources/`: Distilled summaries of ingested sources with key takeaways, quotes, and metadata.
   - `wiki/entities/`: Entity dossiers (people, organizations, platforms, products, tools).
   - `wiki/concepts/`: Topic/concept deep-dives, theories, architectural patterns.
   - `wiki/synthesis/`: Cross-cutting analyses, comparisons, thesis documents, and durable query answers.

3. **Navigation & Audit**:
   - `index.md`: Content-oriented master index declaring `okf_version: "0.3"` and categorizing all wiki pages with one-line summaries (supporting progressive disclosure).
   - `log.md`: Chronological audit log (no frontmatter, `## YYYY-MM-DD` date headings newest-first per OKF v0.3 §9) tracking all vault operations (`ingest`, `query`, `lint`, `refactor`).

---

## 📐 Note Formatting & OKF v0.3 Metadata Standard

Every note created in `wiki/` must include YAML frontmatter compliant with **OKF v0.3**:

```yaml
---
title: "Note Title"
type: entity | concept | source-summary | synthesis
description: "One-sentence summary of this concept."
created: "YYYY-MM-DD"
updated: "YYYY-MM-DD"
tags:
  - domain/topic
status: stable # draft | stable | deprecated (add superseded_by: "/wiki/..." when deprecated)
sources:
  - id: source-slug
    resource: "/raw/source.md"
generated: { by: knowledge-compiler/gemini-pro, at: YYYY-MM-DDTHH:MM:SSZ }
aliases: []
---
```

> **Trust-Tier Integrity (OKF v0.3 §5.3)**: Omit `verified:` on agent-authored notes until explicit human review (`vault-lint --approve-human <note>`). Only verification events with `verified[].at >= generated.at` confer `human-reviewed` or `machine-confirmed` trust.

### Linking Rules
- Prefer standard **OKF v0.3 relative Markdown links** (`[Label](../concepts/Target%20Name.md)`) for cross-tool portability across generic OKF consumers, GitHub, and Obsidian. Obsidian `[[wikilinks]]` remain fully supported and can be converted deterministically via `vault-lint --fix --portable-links`.
- For typed epistemic relationships in frontmatter, use OKF v0.3 §4.1 `x-kc-*` extension keys (`x-kc-corroborates`, `x-kc-complements`, `x-kc-extends`, `x-kc-contradicts`, `x-kc-supersedes`) with bundle-root paths (`"/wiki/concepts/Target.md"`).
- For OKF path fields (`resource`, `sources[].resource`, `superseded_by`, `computation`, `executor.resource`, `attester.resource`), start bundle-root paths with `/` (e.g. `"/raw/deck.pptx"`).
- Ensure reciprocal connections: when note A links to note B as a key dependency/relation, verify note B reflects the relationship.
- **Table Formatting Invariant**: Inside Markdown tables, NEVER escape the pipe character within a wikilink alias (always use `[[Target|Alias]]`, never `[[Target\|Alias]]`). Escaped pipes break Obsidian link graph resolution and vault linters.


---

<!-- BEGIN: VAULT_EXTENSIONS (Append project-specific rules below; NEVER delete, compress, or overwrite the upstream OKF v0.3 protocol above) -->

## 🧩 `aigw-kit-vault` Project Extensions

### 1. Dual-Audience Tags (Human Depth × Diátaxis Quadrant)
- **Depth**: `depth/l1-quickstart` | `depth/l2-operations` | `depth/l3-principles`
- **Diátaxis**: `diataxis/tutorial` | `diataxis/howto` | `diataxis/reference` | `diataxis/explanation`

### 2. Per-Type Body Writing Contract (Soft Skeleton & Cross-LLM Quality Floor)
1. **Mandatory Invariants**: Every note opens with `## TL;DR` containing **3–5 crisp bullet points**, and explicitly attributes technical claims, numbers, and wire examples to `sources[]` / verbatim provenance.
2. **Anti-Padding / Anti-Fabrication Rule**: The per-type headings below are **recommended defaults** to keep cross-LLM structure consistent—NOT rigid fill-in-the-blank quotas. If a section lacks evidence in ingested `raw/` sources, note `"暂无信源支撑"` or omit the section; **never fabricate claims from pre-trained weights just to satisfy a template**.
3. **Recommended Per-Type Skeleton**:
   - `source-summary`: `## TL;DR` → `## 权威条款与 Wire Format 摘录` (keep exact field names, HTTP/SSE examples & provenance) → `## 版本快照与上游漂移线索` → `## 对 aigw-kit 的实现约束` → `## 关联知识节点`
   - `entity`: `## TL;DR` → `## 定位与接入契约` (endpoints, auth, config entrypoints) → `## 校验规则与已知边界` → `## 关联知识节点`
   - `concept`: `## TL;DR` → `## 协议定义与 Wire Format` → `## 判定标准（真支持 / 静默降级 / 硬错误）` → `## 最小探针设计与边界反例` → `## 关联知识节点`
   - `pattern`: `## TL;DR` → `## 适用场景` → `## 参数与故障速查矩阵` → `## 工程不变量与避坑清单` → `## 关联知识节点`
   - `synthesis`: `## TL;DR` → `## 全景对比矩阵 / 架构图` → `## 协议分歧与上游漂移审计` → `## 对 aigw-kit 模块的架构映射` → `## 关联知识节点`

### 3. Upstream Drift Tracking (`upstream-manifest.json`)
- Every authoritative raw source ingested into `raw/` MUST be registered in `upstream-manifest.json` with `upstream_id`, `source_type` (`git_repo` | `http_markdown` | `immutable_spec`), canonical `repo`/`url`, version anchor (`release_tag` / `commit_sha` / `etag` / `spec_version`), `fetched_at`, `local_path`, `sha256`, and `impacted_modules` (`probe`, `sync`, `proxy`, `harness`).
- Prefer `git_repo` (official OpenAPI/SDK repos) and `http_markdown` (`.md` / `llms.txt`) over raw HTML snapshots to prevent layout noise from triggering false drift alerts.

### 4. Clean-Room & Append-Only Maintenance Guardrails
- **Clean-Room Rule**: Zero private company names, internal domains, API keys/tokens, customer dossiers, or local workstation absolute paths anywhere in this repository.
- **Append-Only Customization Rule**: Never replace `GEMINI.md` via full-file overwrite. Always read this file first and apply incremental edits strictly below `<!-- BEGIN: VAULT_EXTENSIONS ... -->`.
