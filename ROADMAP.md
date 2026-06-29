# Roadmap

`secure-local-llm` の構築フェーズ。設計の詳細は [docs/architecture.md](docs/architecture.md) を参照。

| フェーズ | 内容 |
|---|---|
| 0 | 記憶層＋ローカル RAG＋Tauri 土台（検索・取り込み・機密判定の最小） |
| 1 | 機密ゲートウェイ（Presidio＋送信プレビュー＋監査＋4 段階ラベル） |
| 2 | 制御ループ＋検証ゲート＋Claude 連携（Agent SDK・MCP）＋エスカレーション |
| 3 | P2P E2E 同期（Iroh＋Automerge）＋権限・鍵失効 |
| 4 | アプリ機能拡充（サブスク管理・アセット・ターミナル）／プラグイン・運用 |

> 実験的プロジェクトのため、順序・範囲は変わり得ます。
