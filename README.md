# shdw — Out-of-Band Architecture Governance & Agent Hook

> *"The Shadow Proclamation maintains cosmic balance through universal
> treaties and non-negotiable boundaries."*

`shdw` is a high-performance Rust CLI and agent hook designed to manage
architectural decision records (ADRs), global specifications, domain
contracts, and execution rails out-of-band.

Instead of polluting local repositories and git commit histories with working
thoughts, temporary plans, or scattered architectural notes, `shdw` persists
system governance data in an external global store (e.g., SQLite/PostgreSQL)
and injects/asserts boundaries directly into autonomous AI agent context
windows.

---

## Key Concepts

* **Zero-Footprint Governance:** Maintain clean git working trees. All working
  plans, boundary rules, and decision records live outside target codebases.
* **Out-of-Band State:** A central, decoupled database tracks system invariants
  across multiple projects, repositories, and sub-agents.
* **Agent Interception Hooks:** Hooks into AI agents (e.g., Pi agent workflows)
  to inject active constraints into prompts and validate agent-proposed edits
  before they touch disk.
* **Rust Performance:** Ultra-low startup latency (< 2 ms cold start) ensures
  prompt-enrichment hooks remain instantaneous during agent execution loops.

---

## Core Domain & Command Taxonomy

`shdw` structures system governance into four primary functional areas:

* **`shdw treaty`**: Define and inspect cross-cutting boundary rules,
  inter-layer contracts, and architectural rules.
* **`shdw spec`**: Register, sync, and query canonical system specifications
  and API schemas out-of-band.
* **`shdw adr`**: Log, track, and query Architecture Decision Records across
  projects.
* **`shdw assert`**: Validate current project state or proposed agent diffs
  against active treaties and specs.

---

## High-Level Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    Local Repository                     │
│    (Clean Git Tree — No Plan/ADR File Pollution)        │
└────────────────────────────┬────────────────────────────┘
                             │
                     Pi Hook Interceptor
             (pre-prompt inject / pre-commit check)
                             │
                             ▼
┌─────────────────────────────────────────────────────────┐
│                    shdw Rust Harness                    │
│   [Treaty Engine]  [Spec Registry]  [ADR Manager]       │
└────────────────────────────┬────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────┐
│                Global External Database                 │
│         (~/.config/shdw/state.db or PostgreSQL)         │
└─────────────────────────────────────────────────────────┘
```

---

## Status & Roadmap

`shdw` is currently in initial design and active development.

- [ ] Core Rust CLI scaffolding & `clap` parser taxonomy
- [ ] SQLite global state adapter (`rusqlite`)
- [ ] Pi agent hook lifecycle adapter (pre-prompt / validation)
- [ ] Cross-repository boundary assertion engine

---

## License

MIT / Apache 2.0
