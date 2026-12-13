<div align="center">

# OpenTrope（开梗）

**`OpenCode` writes `Code`. `OpenTrope` writes `Trope`.**

*Open-source AI writing & interactive-roleplay agent built for long-form serial fiction, SillyTavern asset compatibility, and clean-room narrative state tracking.*

*兼顾严肃网文生产力与沉浸式剧场推演（RP）的新一代开源原生写作 Agent*

[![npm](https://img.shields.io/npm/v/opentrope?style=flat-square)](https://www.npmjs.com/package/opentrope)
[![CI](https://img.shields.io/github/actions/workflow/status/opentrope/opentrope/ci.yml?branch=main&style=flat-square&label=ci)](https://github.com/opentrope/opentrope/actions/workflows/ci.yml)
[![License: AGPL-3.0-only](https://img.shields.io/badge/license-AGPL--3.0--only-4f46e5.svg?style=flat-square)](https://github.com/opentrope/opentrope/blob/main/LICENSE)

[Documentation (opentrope.com)](https://opentrope.com) · [Repository](https://github.com/opentrope/opentrope) · [English README](https://github.com/opentrope/opentrope/blob/main/README.md) · [简体中文](https://github.com/opentrope/opentrope/blob/main/README.zh.md) · [Contributor & Agent Guide](https://github.com/opentrope/opentrope/blob/main/AGENTS.md) · [Changelog](https://github.com/opentrope/opentrope/blob/main/CHANGELOG.md) · [Contributing](https://github.com/opentrope/.github/blob/main/CONTRIBUTING.md)

</div>

> [!WARNING]
> **Alpha software.** OpenTrope is in early alpha (`0.1.0-alpha.x`). Commands, config keys, and on-disk formats may change between releases without migration. Back up your manuscripts and use it at your own risk.

---

## What Is OpenTrope?

**OpenTrope** (`opentrope` / `otr`) unites three worlds into a single local-first, `AGPL-3.0-only` agent runtime:

1. **Multi-Model Agent Runtime (`OpenCode` Layered Base)** — Bun + TypeScript client-server core, terminal TUI (`@opentui/solid`), and a **universal custom `baseURL` provider gateway** with zero vendor-locked authentication, three-tier model slots (`main`, `planner`, `logistics`), `providerID/modelID` references, and `(provider_id, model_glob)` concurrent preset routing.
2. **SillyTavern Asset Compatibility (`packages/tavern-compat`)** — Lossless CCv2/CCv3 PNG & JSON character cards (including World/Ensemble Host Cards with negative/positive `insertion_order`), recursive World Info evaluation, multi-role Chat Completion Presets, Regex pipelines, and an **offline QuickJS WASM sandbox** for World Info EJS macros that blocks untrusted remote CDN script execution.
3. **Structured Web-Novel Engineering & Clean-Room State (`packages/story-core` & `packages/story-state`)** — Three primary modes (`plan`, `write`, `tavern`), **Stream-to-Disk** decoupled prose generation, a clean-room MVU dynamic variable tree with Copy-on-Write branch snapshots, hierarchical summaries, dual-track settlement, built-in `/story-*` oh-story workflows and 7 specialized subagents, and a bidirectional **Book → Tavern Pack → RP → Novel** workflow.

---

## Core Architecture Overview

| Layer | Packages | Attribution / Notes | Responsibility |
| :--- | :--- | :--- | :--- |
| **Story & Native TUI** | `packages/story-state`<br/>`packages/story-core`<br/>`packages/tui-story` | `AGPL-3.0-only` (clean-room state & native TUI) | MVU dynamic variable tree, CoW snapshots, dual-track settlement, three-mode orchestration, Stream-to-Disk guard, Book-to-Tavern & chat importers, native TUI panels. |
| **Tavern Compatibility Engine** | `packages/tavern-compat` | `AGPL-3.0-only` (with `SillyTavern` attribution) | CCv2/CCv3 PNG/JSON codecs, World Info recursion engine, Preset PromptManager, Regex scripts, macro parser, offline QuickJS WASM EJS sandbox. |
| **Upstream-Trackable Base** | `packages/schema`<br/>`packages/core`<br/>`packages/cli`<br/>`packages/tui`<br/>`packages/app` | `AGPL-3.0-only` (retaining `OpenCode` MIT notices) | Upstream-trackable layered fork: universal custom Base URL gateway, 3-tier model slots, `opentrope`/`otr` CLI, and isolated `~/.config/opentrope` runtime state. |

---

## Repositories

| Repository | Description | Links |
| :--- | :--- | :--- |
| **[`opentrope/opentrope`](https://github.com/opentrope/opentrope)** | Main Bun + TypeScript monorepo containing the CLI/TUI runtime, Tavern compatibility engine, MVU state store, and writing skills. | [README](https://github.com/opentrope/opentrope/blob/main/README.md) · [简体中文](https://github.com/opentrope/opentrope/blob/main/README.zh.md) · [Changelog](https://github.com/opentrope/opentrope/blob/main/CHANGELOG.md) |
| **[`opentrope/opentrope-site`](https://github.com/opentrope/opentrope-site)** | Bilingual documentation portal & static config schema hosted at **[opentrope.com](https://opentrope.com)**. | [Website](https://opentrope.com) · [简体中文](https://opentrope.com/zh/) |
| **[`opentrope/.github`](https://github.com/opentrope/.github)** | Organization profile, contribution guidelines, security policy, and community issue/PR templates. | [Contributing](https://github.com/opentrope/.github/blob/main/CONTRIBUTING.md) · [Security](https://github.com/opentrope/.github/blob/main/SECURITY.md) |
| `opentrope/opentrope-hub` *(Planned — Phase 3)* | Community registry for starter CCv3 cards, Lorebook templates, writing presets, and genre packs. | Planned |

---

## Quick Start

```bash
npm i -g opentrope
otr
```

Documentation lives on **[opentrope.com](https://opentrope.com)** ([English](https://opentrope.com/guide/introduction/) · [简体中文](https://opentrope.com/zh/guide/introduction/)) alongside repository guides:

- **[Overview, Installation & Features (English)](https://github.com/opentrope/opentrope/blob/main/README.md)**
- **[项目介绍、安装与功能说明（简体中文）](https://github.com/opentrope/opentrope/blob/main/README.zh.md)**
- **[Repository Layout, Branch Model & Contributor Guide (`AGENTS.md`)](https://github.com/opentrope/opentrope/blob/main/AGENTS.md)**
- **[Release History (`CHANGELOG.md`)](https://github.com/opentrope/opentrope/blob/main/CHANGELOG.md)**
- **[Contributing Guidelines](https://github.com/opentrope/.github/blob/main/CONTRIBUTING.md)** & **[Security Policy](https://github.com/opentrope/.github/blob/main/SECURITY.md)**

---

## Open-Source Compliance & Attribution

OpenTrope is licensed under **GNU AGPL-3.0-only** ([`LICENSE`](https://github.com/opentrope/opentrope/blob/main/LICENSE)) and preserves every upstream notice in [`NOTICE`](https://github.com/opentrope/opentrope/blob/main/NOTICE):

- Built as a fork of MIT-licensed OpenCode (`anomalyco/opencode`), keeping upstream `@opencode/*` packages and MIT notices intact.
- Adapts MIT-licensed writing methodology, skills, genre packs, and subagent roles from oh-story-claudecode (`zenstory-ai/oh-story-claudecode`) with preserved MIT notices.
- Isolates AGPL-3.0 SillyTavern-compatible algorithms (`SillyTavern/SillyTavern`) in `packages/tavern-compat` with preserved attribution.
- Implements dynamic variable trees, hierarchical summaries, floor logs, and future Desktop `postMessage` RPC shims strictly via **clean-room engineering** without copying source code from unlicensed third-party plugins.

OpenTrope is an independent community project and is not affiliated with or endorsed by the OpenCode, oh-story, or SillyTavern teams.
