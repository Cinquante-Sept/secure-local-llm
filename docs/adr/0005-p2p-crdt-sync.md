# 0005. サーバレス P2P 同期（Iroh ＋ Automerge）

- Status: accepted
- Date: 2026-06-29
- Deciders: Cinquante-Sept

## Context

中央サーバを持たずに、メンバー間で記憶を同期したい（要件：サーバレス）。

## Decision

Iroh（P2P 接続）＋ Automerge（CRDT）で、E2E 暗号のうえ直接同期する。Automerge を正本、sqlite-vec を派生検索索引とし、権限（ラベル）に応じた選択同期を行う。

## Consequences

- サーバ不要。オフライン編集は CRDT で自動マージ。Rust 一貫で殻（Tauri）と同居しやすい。
- メンバー識別・鍵交換・離脱失効の具体設計が最難関（未決事項）。

## Alternatives considered

- 中央同期サーバ：サーバレス要件に反する。却下。
- Yjs／Loro：構造化された記憶レコードには Automerge が好適と判断。保留。
