# Contributing

This is an **experimental, portfolio / showcase project** developed by the **Cinquante-Sept** team. Development is **team-led**: we generally **do not accept external pull requests**. You are welcome to read the code, fork it for your own use, or open an issue — the conventions below document how the team works internally.

## Workflow (GitHub Flow)

1. `main` is always green and protected — no direct pushes.
2. Branch off `main` using a descriptive name:
   - `feat/...` new feature · `fix/...` bug fix · `docs/...` documentation
   - `chore/...` tooling/build · `ci/...` pipelines · `refactor/...` internal change
3. Open a Pull Request. CI must pass and at least one review is required.
4. Merges use **squash** to keep history linear.

## Commit messages

Use [Conventional Commits](https://www.conventionalcommits.org/):

```
feat(gateway): add reversible tokenization for client names
fix(sync): handle peer disconnect during merge
docs: update architecture diagram
```

## Local setup

In short (Windows): Rust (rustup), Node LTS + pnpm, Python 3.12 + uv, MS C++ Build Tools + WebView2, Ollama. See [docs/architecture.md](docs/architecture.md) for the system layout.

## Code style

- Rust: `cargo fmt` + `cargo clippy` (no warnings).
- Python: `ruff` (format + lint).
- TypeScript: `prettier` + `eslint`.
- Run formatters/linters before opening a PR; CI enforces them.

## Never commit secrets

Real data, API keys, and the token vault must never be committed. `data/`, `.env`, and `**/vault/` are gitignored — keep it that way. If you add a config example, use placeholders only.
