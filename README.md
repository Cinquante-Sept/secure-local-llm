# secure-local-llm

![License](https://img.shields.io/badge/license-Apache--2.0-blue)
![Status](https://img.shields.io/badge/status-experimental-orange)
![Platform](https://img.shields.io/badge/platform-Windows-lightgrey)

A local-first knowledge base that lets a small team use cloud LLMs (such as Claude) on **confidential** data — without the secrets ever leaving your machine.

> **Status: experimental / work-in-progress.** This repository is a design-and-architecture showcase that is being built in the open. It is not production-ready and should not be trusted with real secrets yet.

## Why

Teams want the reasoning power of frontier cloud models, but can't expose confidential business data (clients, contracts, internal code) to a third party. `secure-local-llm` resolves that tension:

- It keeps a **private, searchable memory** of your documents locally.
- It does as much work as possible **on-device** with local models.
- It only sends **redacted, reversibly tokenized** context to the cloud when a task genuinely needs frontier reasoning — then **re-hydrates** the result locally.

The cloud model never sees real names, numbers, keys, or source corpus — only placeholders it can reason over.

## Key ideas

- **Local secure memory (RAG)** — instant retrieval over your own corpus, fully offline.
- **Reversible redaction gateway** — detect → tokenize → send → restore. Not lossy masking.
- **Verification-gated escalation** — run locally first; escalate to the cloud only when a deterministic check (tests/types for code, a rubric for prose) fails. Saves tokens, keeps quality.
- **Serverless P2P sync** — team members sync via end-to-end-encrypted CRDTs, no central server.
- **4-tier sensitivity** — public / internal / confidential / secret, driving both egress policy and sync permissions.

## Architecture

![Architecture](docs/assets/process-arch.svg)

A single desktop app (Tauri) co-locates a React UI, a Rust core (P2P sync, crypto, the reversible-token vault), a Python AI sidecar (orchestration, verification gate, Presidio redaction, RAG, Claude Agent SDK), and a local model runtime (Ollama). Full design in [docs/](docs/).

## Tech stack

| Layer | Tech |
|---|---|
| Desktop shell + UI | Tauri 2 (Rust) · React (TypeScript) |
| Secure core | Rust — Iroh (P2P) · Automerge (CRDT) · crypto · token vault |
| AI sidecar | Python (FastAPI) — Claude Agent SDK · MCP · Microsoft Presidio |
| Memory / RAG | BGE-M3 embeddings · sqlite-vec |
| Local models | Ollama — Qwen3 · Qwen2.5-Coder · Gemma 4 · BGE-M3 |

## Documentation

Documentation lives in [`docs/`](docs/) (written in Japanese):

- [Architecture](docs/architecture.md) — design overview.
- [Architecture Decision Records](docs/adr/) — the "why" behind key choices.
- [Roadmap](ROADMAP.md) — build phases.
- [Design overview](docs/local-llm-claude-design-overview.md) — visual walkthrough.

## Status & roadmap

Currently at the design / scaffolding stage. See [ROADMAP.md](ROADMAP.md) for the build phases.

## Contributions

Developed by the **Cinquante-Sept** team and shared as a portfolio / reference. Development is **team-led** — external pull requests are generally not accepted. You are welcome to read, fork, or open an issue. See [CONTRIBUTING.md](CONTRIBUTING.md) for how we work and [SECURITY.md](SECURITY.md) for security reports.

## License

[Apache-2.0](LICENSE) © Cinquante-Sept
