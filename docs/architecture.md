# アーキテクチャ概要

`secure-local-llm` の設計をまとめます。決定の経緯は [ADR](adr/)、計画は [ROADMAP](../ROADMAP.md)、図での視覚的な全体像は [design overview](local-llm-claude-design-overview.md) を参照してください。

## 全体像

![プロセス／データ構成](assets/process-arch.svg)

1 つの Tauri アプリの中に、React UI・Rust コア（P2P 同期／暗号／トークン保管庫）・Python AI サイドカー（オーケストレーション／検証ゲート／Presidio ゲートウェイ／RAG／Claude Agent SDK）・Ollama ランタイムが同居します。クラウド側にいるのは Claude のみで、アプリの枠＝機密境界。境界を出るのは伏せた情報だけ、戻りは手元で実値に復元します。

## コンポーネント

- **デスクトップ殻（Rust / Tauri 2）**：ウィンドウ・トレイ・自動更新、Python サイドカー／Ollama の起動・監視、フロントからの `invoke` の振り分け。
- **UI（React / TypeScript）**：検索／取り込み・機密確認／サブスク管理／監査／ポリシー編集／実行・ターミナル。
- **Rust コア（`crates/`）**：`sync`（Iroh＋Automerge）・`crypto`（E2E 暗号・鍵）・`vault`（トークン復元表）・`core-types`（共有型）。
- **Python AI サイドカー（FastAPI）**：`orchestrator`（ルータ＋実行ループ＋エスカレーション）・`gate`（検証ゲート）・`gateway`（Presidio）・`rag`（埋め込み＋sqlite-vec）・`llm`（Ollama 接続）・`claude`（Agent SDK／MCP）。
- **Ollama**：役割別ローカルモデル。生成系はスワップ、埋め込みは常駐。

## データモデル・ストレージ

- **記憶レコード**：`id, project_id, group_id, label(公開/社内/機密/極秘), title, body, source, embeddings, created_at, version`。
- **正本**：`data/automerge/`（CRDT・同期対象）。**索引**：`data/index.sqlite`（sqlite-vec・正本から再生成可能）。
- **監査ログ**：`data/audit.log`。**保管庫**：`data/vault/`（復元表・鍵）。`data/` は gitignore（同期もコミットもしない）。

## 主要フロー：検証ゲート ＋ 境界往復

![タスク実行シーケンス](assets/sequence.svg)

ローカルで一次実行し検証ゲートにかける。合格なら完成（Claude トークン 0）。不合格のときだけ、Presidio でトークナイズして機密境界の外（Claude）へ伏せた仕様を送り、返ってきた計画を手元で実値に復元して再実行する。境界を越えた送信は全件監査ログに記録。

## セキュリティ：4 段階の機密度

| ラベル | Claude 送信 | 同期／閲覧 |
|---|---|---|
| 公開 | そのまま可 | 全員 |
| 社内 | トークナイズして可 | 社内 |
| 機密 | 既定不可（時限／一度の許可で可） | 権限保持者 |
| 極秘 | 送信不可（ローカル完結） | 限定 |

復元表と鍵は Rust 保管庫＋OS キーチェーンに隔離し、同期もコミットもしない（[ADR-0006](adr/0006-token-vault-isolation.md)）。

## インターフェース（プロセス間）

| 経路 | 方式 |
|---|---|
| UI ↔ Rust 殻 | Tauri `invoke` ＋ イベント |
| Rust ↔ Python | localhost HTTP（FastAPI） |
| Python ↔ Ollama | HTTP（OpenAI 互換 / Ollama API） |
| Python ↔ Claude | Claude Agent SDK（subagent で文脈隔離）＋ MCP |

## 非機能（要点）

- 一次応答はローカルで対話的。重い処理はバッチ／エスカレーション。
- 専用 VRAM 8〜12GB 前提（[ADR-0009](adr/0009-local-model-selection.md)）。生成系はスワップ、埋め込みは常駐。
- ローカル機能はオフライン動作（Claude 利用時のみ要ネット）。索引は再生成可、保管庫は平文化禁止。
- 当面 Windows 専用（[ADR-0010](adr/0010-windows-first.md)）。

## リポジトリ構成（抜粋）

```text
apps/desktop/         # Tauri（src=React/TS, src-tauri=Rust殻）
crates/               # Rust基盤: sync / crypto / vault / core-types
services/ai-sidecar/  # Python(FastAPI): orchestrator/gate/gateway/rag/llm/claude
mcp/ config/ data/(gitignore) docs/ scripts/
```

主要な設計判断の理由は [ADR](adr/) を参照してください。
