# Contributing to OpenTrope

Thank you for your interest in contributing to **OpenTrope**! Whether you are fixing a World Info edge case, improving bilingual documentation, adding a provider template, or refining writing skills, this guide outlines how to contribute cleanly and safely.

---

## 1. Licensing & Modular Package Boundaries

OpenTrope is distributed under a unified **GNU AGPL-3.0-only** license. To keep upstream synchronization smooth and attribution clear, the main `opentrope/opentrope` monorepo organizes packages by functional responsibility:

1. **Story & Native TUI (`packages/story-state`, `packages/story-core`, `packages/tui-story`)**
   - Houses the clean-room MVU dynamic variable tree, CoW snapshots, three-mode orchestration, writing skills, Book-to-Tavern / chat importers, and native TUI panels.
2. **Tavern Compatibility Engine (`packages/tavern-compat`)**
   - Houses SillyTavern-compatible codecs, World Info triggers, Preset PromptManager, Regex scripts, and offline QuickJS WASM sandboxing. Retain AGPL-3.0 license headers and `SillyTavern` attributions where adapted.
3. **Upstream-Trackable Base (`packages/schema`, `packages/core`, `packages/cli`, `packages/tui`, `packages/app`)**
   - Retains upstream `OpenCode` file paths and MIT license notices so upstream fixes can merge cleanly.

### Clean-Room & Third-Party Asset Policy (Mandatory)

- **No copying from unlicensed repositories**: Repositories without an explicit OSI-approved license remain All Rights Reserved by default. Any interoperability (such as dynamic variable schemas, `{{xbgetvar::...}}` macro bindings, or Desktop RPC shims) must be implemented purely via clean-room design from observable data formats.
- **No copyrighted stories, cards, or third-party presets in Git**: Never commit third-party PNG character cards, private API keys, copyrighted novel excerpts, or paid/community presets into the repository or test fixtures. Always use **100% synthetic minimal fixtures** in unit and integration tests.

---

## 2. Development Setup

### Main Monorepo (`opentrope/opentrope`)

Requires **Bun `1.4.4`** (pinned in root `package.json`). The default branch is `main`; `dev` is an untouched upstream mirror — always branch from and target `main`.

```bash
bun install
# Tests are guarded at repo root; run them from package directories:
(cd packages/story-core && bun test)
bun run test:e2e
```

See [`AGENTS.md`](https://github.com/opentrope/opentrope/blob/main/AGENTS.md) in `opentrope/opentrope` for the full package layout, upstream sync model, style guide, and verification commands.

When updating user-facing documentation, keep **English (`README.md`)** and **Simplified Chinese (`README.zh.md`)** synchronized.

---

## 3. Pull Request Checklist

Before opening a pull request, please verify:

- [ ] Changes respect modular package boundaries, upstream attributions, and clean-room rules.
- [ ] Unit tests are added or updated and pass locally (run from affected package directories, plus `bun run test:e2e` for cross-package changes).
- [ ] No real user cards, third-party preset text, or credentials appear in diffs or test fixtures.
- [ ] New CLI flags, config keys (`opentrope.jsonc`), or macro behaviors are documented in both EN and ZH where relevant.
- [ ] Commit messages are concise, imperative, and scoped (e.g. `feat(tavern-compat): support negative insertion_order sorting`).

---

## 4. Reporting Bugs & Compatibility Issues

- **General bugs & feature requests**: Use the structured issue forms in `.github/ISSUE_TEMPLATE/`.
- **Card / Preset compatibility issues**: Use the **Card / Preset Compatibility Report** template and attach only a minimal, sanitized, or synthetic reproduction JSON.
- **Security vulnerabilities**: Do **not** open a public issue. Follow [`SECURITY.md`](SECURITY.md).
