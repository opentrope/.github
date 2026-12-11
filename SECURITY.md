# Security Policy

## Reporting a Vulnerability

Please **do not** report security vulnerabilities through public GitHub issues, pull requests, or discussions.

Instead, report suspected vulnerabilities privately using **GitHub Security Advisories** ("Report a vulnerability" under the **Security** tab of the affected `opentrope/*` repository).

When submitting a report, please include:

- Affected repository, package, and version or commit SHA
- Clear description of the security boundary bypassed (sandbox escape, credential leak, path traversal, remote code loading, etc.)
- Minimal proof-of-concept or synthetic reproduction steps
- Potential impact and any suggested remediation

We aim to acknowledge reports within **72 hours** and coordinate disclosure responsibly once a fix is ready.

---

## OpenTrope Security Model & Boundaries

OpenTrope processes untrusted community assets (PNG/JSON character cards, Lorebooks, Chat Completion Presets, Regex scripts, and chat exports) alongside user-supplied LLM API credentials. The following security guarantees are core invariants — any violation is treated as a high-severity security bug:

1. **Zero Remote Script Execution in CLI / TUI**
   - Third-party `extensions.tavern_helper` entries referencing external CDNs (such as remote ESM imports) are **never fetched or executed** in the CLI/TUI runtime. Known MVU and `should_scan` hooks are intercepted and mapped to local declarative runtime primitives.
2. **Offline QuickJS WASM Sandboxing**
   - World Info EJS templates and dynamic expressions execute inside an isolated offline **QuickJS WASM** runtime with strict CPU timeout, memory ceiling, and no filesystem, environment, or network bindings.
3. **Manuscript Protection (`plan` Mode)**
   - In `plan` mode, manuscript directories (`正文/`) are enforced read-only so planning sessions cannot accidentally overwrite drafted chapters.
4. **Desktop Frontend Isolation (Phase 2)**
   - Optional interactive card UIs in Desktop run inside strict CSP-sandboxed `iframe` containers communicating only via an allowlisted, clean-room `postMessage` RPC bridge.
5. **Credential Hygiene**
   - Custom `baseURL` API keys and provider headers must never be written into exported cards, `variables.current.json`, logs, or crash reports.

---

## Supported Versions

During the `0.1.x-alpha` pre-release phase, security fixes are applied to the latest `main` branch and newest pre-release tag.
