# 0008. ポリグロット構成（Rust／Python／TypeScript）

- Status: accepted
- Date: 2026-06-29
- Deciders: Cinquante-Sept

## Context

セキュア＆常駐の核、AI 処理、UI とで、適材適所の言語が異なる。

## Decision

Rust（殻・同期・暗号・保管庫）／Python（AI：Claude Agent SDK・Presidio・RAG）／TypeScript ＋ React（UI）に分割する。つなぎは Tauri `invoke`・localhost HTTP・MCP。

## Consequences

- 各領域で最良の生態系を使える。役割分離で衝突しにくい。
- 3 言語のツールチェーンと CI が必要（学習・整備コスト）。

## Alternatives considered

- 単一言語に寄せる：いずれかの領域でエコシステムが弱くなる。却下。
