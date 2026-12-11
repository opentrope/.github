<div align="center">

# OpenTrope（开梗）

**`OpenCode` writes `Code`. `OpenTrope` writes `Trope`.**

*Open-source native writing & tavern agent built for long-form serial fiction, SillyTavern asset compatibility, and clean-room narrative state tracking.*

*兼顾严肃网文生产力与沉浸式剧场推演（RP）的新一代开源原生写作 Agent*

[![License: AGPL-3.0](https://img.shields.io/badge/License-AGPL--3.0-4f46e5.svg)](https://www.gnu.org/licenses/agpl-3.0.html)
[![Portal & Docs](https://img.shields.io/badge/Docs-opentrope.com-6366f1.svg)](https://opentrope.com/)
[![简体中文文档](https://img.shields.io/badge/简体中文-opentrope.com%2Fzh-f59e0b.svg)](https://opentrope.com/zh/)

[Website & Docs](https://opentrope.com/) · [简体中文文档](https://opentrope.com/zh/) · [Quick Start](https://opentrope.com/guide/quick-start/) · [Architecture](https://opentrope.com/reference/architecture/) · [Release RSS](https://opentrope.com/feed.xml) · [LLMs Index](https://opentrope.com/llms.txt)

</div>

---

## What Is OpenTrope?

**OpenTrope** (`opentrope` / `otr`) unites three worlds into a single local-first, AGPL-3.0 agent runtime:

1. **Multi-Model Agent Runtime (`OpenCode` Layered Base)** — Bun + TypeScript client-server core, terminal TUI (`@opentui/solid`), and a **universal custom `baseURL` provider gateway** with zero vendor-locked authentication, three-tier model slots (`main`, `planner`, `logistics`), and `(provider_id, model_glob)` concurrent preset routing.
2. **100% SillyTavern Asset Compatibility (`packages/tavern-compat`)** — Lossless CCv2/CCv3 PNG & JSON character cards (including World/Ensemble Host Cards with negative/positive `insertion_order`), recursive World Info evaluation, multi-role Chat Completion Presets, Regex pipelines, and an **offline QuickJS WASM sandbox** for World Info EJS macros that blocks untrusted remote CDN script execution.
3. **Structured Web-Novel Engineering & Clean-Room State (`packages/story-core` & `packages/story-state`)** — Three primary modes (`plan`, `write`, `tavern`), **Stream-to-Disk** decoupled prose generation, a clean-room MVU dynamic variable tree with Copy-on-Write branch snapshots, hierarchical summaries, dual-track settlement, 14+ writing skills, 22 genre packs, 7 specialized subagents, and a bidirectional **Book → Tavern Pack → RP → Novel** flywheel.

---

## Core Architecture Overview

| Layer | Packages | Attribution / Notes | Responsibility |
| :--- | :--- | :--- | :--- |
| **Story & Native TUI** | `packages/story-state`<br/>`packages/story-core`<br/>`packages/tui-story` | `AGPL-3.0-only` (clean-room state & native TUI) | MVU dynamic variable tree, CoW snapshots, dual-track settlement, three-mode orchestration, Stream-to-Disk guard, Book-to-Tavern & chat importers, native TUI panels. |
| **Tavern Compatibility Engine** | `packages/tavern-compat` | `AGPL-3.0-only` (with `SillyTavern` attribution) | CCv2/CCv3 PNG/JSON codecs, World Info recursion engine, Preset PromptManager, Regex scripts, macro parser, offline QuickJS WASM EJS sandbox. |
| **Upstream-Trackable Base** | `packages/schema`<br/>`packages/core`<br/>`packages/cli`<br/>`packages/tui`<br/>`packages/app` | `AGPL-3.0-only` (retaining `OpenCode` MIT notices) | Upstream-trackable layered fork: universal custom Base URL gateway, 3-tier model slots, `opentrope`/`otr` CLI, and Phase 2 Desktop sandbox. |

---

## Repositories

| Repository | Description | Links |
| :--- | :--- | :--- |
| **[`opentrope/opentrope`](https://github.com/opentrope/opentrope)** | Main Bun + TypeScript monorepo containing the CLI/TUI runtime, Tavern compatibility engine, MVU state store, and writing skills. | [Architecture](https://opentrope.com/reference/architecture/) |
| **[`opentrope/opentrope-site`](https://github.com/opentrope/opentrope-site)** | Unified same-origin brand portal and bilingual (EN / ZH) Starlight documentation at `https://opentrope.com`. | [opentrope.com](https://opentrope.com/) |
| **[`opentrope/.github`](https://github.com/opentrope/.github)** | Organization profile, contribution guidelines, security policy, and community issue/PR templates. | [CONTRIBUTING](https://github.com/opentrope/.github/blob/main/CONTRIBUTING.md) |
| `opentrope/opentrope-hub` *(Planned — Phase 3)* | Community registry for starter CCv3 cards, Lorebook templates, writing presets, and genre packs. | [Roadmap](https://opentrope.com/reference/architecture/#roadmap) |

---

## Quick Start

```bash
npm i -g opentrope
otr
```

Explore the complete guides at **[opentrope.com](https://opentrope.com/)** or jump directly to:

- **[Introduction & Three Modes (`plan` / `write` / `tavern`)](https://opentrope.com/guide/introduction/)**
- **[Custom Base URL Providers & 3-Tier Model Slots](https://opentrope.com/guide/providers/)**
- **[Character Cards, Ensemble Lorebooks & QuickJS Sandbox](https://opentrope.com/tavern/cards-and-lorebooks/)**
- **[Presets, Stream-to-Disk & Clean-Room MVU Variables](https://opentrope.com/tavern/presets-and-mvu/)**
- **[Writing Skills, Subagents & Dual-Ecosystem Flywheel](https://opentrope.com/skills/writing-workflow/)**

---

## Open-Source Compliance & Attribution

OpenTrope is licensed under **GNU AGPL-3.0** and respects every upstream boundary:

- Incorporates MIT-licensed foundations from [`anomalyco/opencode`](https://github.com/anomalyco/opencode) and workflow methodology inspired by [`zenstory-ai/oh-story-claudecode`](https://github.com/zenstory-ai/oh-story-claudecode) with preserved MIT notices.
- Isolates AGPL-3.0 SillyTavern-compatible algorithms in `packages/tavern-compat` with preserved attribution to [`SillyTavern/SillyTavern`](https://github.com/SillyTavern/SillyTavern).
- Implements dynamic variable trees, hierarchical summaries, floor logs, and future Desktop `postMessage` RPC shims strictly via **clean-room engineering** without copying source code from unlicensed third-party plugins.
