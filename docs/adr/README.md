# Architecture Decision Records (ADR)

重要な設計判断を 1 件 1 ファイルで記録します。形式は軽量（[MADR](https://adr.github.io/madr/) 系）。新しい決定は [`template.md`](template.md) を複製して追加してください。

## ルール

- 番号はゼロ詰めの連番。**削除・再利用しない**（覆すときは新しい ADR を作り、旧 ADR の Status を `superseded by ADR-XXXX` にする）。
- 1 ADR ＝ 1 決定。短く。
- Status: `proposed` → `accepted`（→ `superseded`）。

## 一覧

| # | 決定 | Status |
|---|---|---|
| [0001](0001-local-first-orchestration.md) | ローカル主導 ＋ オンデマンド Claude | accepted |
| [0002](0002-reversible-redaction-gateway.md) | 可逆リダクションゲートウェイ（Presidio） | accepted |
| [0003](0003-verification-gated-escalation.md) | 検証ゲート型エスカレーション | accepted |
| [0004](0004-four-tier-sensitivity.md) | 4 段階の機密度ラベル | accepted |
| [0005](0005-p2p-crdt-sync.md) | サーバレス P2P 同期（Iroh ＋ Automerge） | accepted |
| [0006](0006-token-vault-isolation.md) | トークン復元表の隔離 | accepted |
| [0007](0007-tauri-desktop-shell.md) | デスクトップ殻に Tauri 2 | accepted |
| [0008](0008-polyglot-architecture.md) | ポリグロット構成（Rust／Python／TS） | accepted |
| [0009](0009-local-model-selection.md) | ローカルモデル選定（8–12GB） | accepted |
| [0010](0010-windows-first.md) | 当面 Windows 専用 | accepted |
