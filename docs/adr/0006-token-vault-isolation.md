# 0006. トークン復元表の隔離

- Status: accepted
- Date: 2026-06-29
- Deciders: Cinquante-Sept

## Context

可逆トークナイズ（ADR-0002）の復元表が漏れると、匿名化の意味が全て崩れる。

## Decision

復元表と鍵は Rust の保管庫＋OS キーチェーンに隔離し、**同期対象外・コミット禁止・平文バックアップ禁止** とする。

## Consequences

- 漏洩面を最小化できる。
- 復元表は端末間で共有されない（各端末ローカル）。運用上の制約になる。

## Alternatives considered

- 復元表も同期する：利便性は上がるが漏洩リスクが大きい。却下。
