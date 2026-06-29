# 0010. 当面 Windows 専用

- Status: accepted
- Date: 2026-06-29
- Deciders: Cinquante-Sept

## Context

チームの手持ちは Windows。配布・検証先を絞りたい。

## Decision

当面 Windows 専用で開発・配布する。設計はクロスプラットフォーム可能に保ち、Mac 対応は将来検討とする。

## Consequences

- 配布・検証が単純。PowerShell ターミナル機能とも整合する。
- 当面 Mac／Linux 利用者は対象外。

## Alternatives considered

- 最初からフルクロス（Win／Mac／Linux）：検証コストが最大で、初期は過剰。却下。
