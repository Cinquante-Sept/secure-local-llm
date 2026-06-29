# ローカルLLM × Claude 設計まとめ（全体像）

> セキュアな社内記憶をローカルLLMに持たせ、機密を伏せてClaudeと協働する開発環境の設計概要。
> **前提（合意済み）：ローカル実行ループ ＋ 検証ゲート ＋ オンデマンドClaude のハイブリッド制御。**
> 作成: 2026-06-21 ／ ステータス: ドラフト（チーム共同開発用）

> [!NOTE]
> 図は `assets/` 内の手書きSVG（自前の背景・配色を焼き込み済み）。GitHub・VS Code・ブラウザのいずれでもチャットと同じ見た目で表示されます。

---

## 0. 決定事項（この設計の土台）

- **機密に触れるのは常にローカル側**。データ面はローカル固定で、外には出さない。
- **制御はローカルの常駐ループが持つ**。Claude は「必要な時だけ呼ぶ高性能サブルーチン」。
- **ローカルの判定精度に依存しない**。事前に難しさを当てず、*やってから検証で落とす*。
- **エスカレーションは非対称コストで保守的に倒す**（誤escalate＝トークン損だけ／誤自己処理＝品質事故）。
- **知能（計画・難所）は外注、実行ループは手元**。ローカルモデルに賢いオーケストレータを期待しない。

---

## 1. システム全体像

![システム全体像：社内データ→ローカルLLM＋メモリ→機密ゲートウェイ→Claude。境界を出るのは伏せた情報のみ、戻りは実値に復元。下段はP2Pサーバレス同期](assets/overview.svg)

**読み方**：アプリ境界＝機密境界。クラウド側にいるのは Claude だけで、境界を出るのは「伏せた情報のみ」、戻りは手元で実値に復元します。同期はメンバー間 P2P で、権限（機密度ラベル）に応じて選択的に行います。

---

## 2. タスク分担 ―― 誰にやらせるか

「完全な機密が必要か」×「高度な推論が必要か」の2軸で振り分けます。

![タスク分担マトリクス：機密不要×軽い／機密必要×軽いはローカル単独でトークン0、機密不要×高度はClaude単独、機密必要×高度はハイブリッド](assets/task-split.svg)

あなたの主要例（**機密資料の作成**・**MVP開発**）はいずれも右下のハイブリッド。Claude は匿名化データで“設計図”だけを作り、実値での生成・実行・テストはローカルが担います。これで Claude は構造分のトークンしか使わず、機密も境界を越えません。

**機密を含む高度タスクの受け渡し**：①ローカル（要約＋トークナイズ）→ ②Claude（設計・コード雛形）→ ③ローカル（再注入・実行・テスト）。

---

## 3. 制御モデル ―― 検証ゲート型エスカレーション

「ローカル主導は判定精度が出ないと破綻する」という懸念への答え。**ルータの予測精度ではなく、検証ゲートの確実さに賭ける**のが核です。

![検証ゲート型エスカレーション：入口ルータ→ローカル実行→検証ゲート→合格なら完成（トークン0）／不合格はClaudeを計画・難所だけ呼んで再実行。下段にエスカレーション階段](assets/control-loop.svg)

- **コードは決定的に検証できる**（テスト・型・lint・サンドボックス実行）→ 事故検知はほぼ100%が現実的。
- **文書はソフト検証**（ルーブリック＋自己整合性＋Claude の安価レビュー）で代替。
- **非対称コスト**で保守的に倒すので、ルータが完璧でなくても破綻しない。
- **エスカレーション階段**：ローカル → 自己整合N回 → Claude Haiku → Claude Opus（コストは必要な分だけ上昇）。

---

## 4. 技術スタック（6レイヤ）

![6レイヤ技術スタック：①Tauri ②Claude Agent SDK＋検証ゲート＋MCP ③Presidio ④Ollama/llama.cpp＋Qwen3.6/GLM-5.1 ⑤埋め込み＋sqlite-vec/LanceDB ⑥Iroh＋Automerge](assets/stack.svg)

| # | レイヤ | 役割 | 推奨技術 | 備考・代替 |
|---|---|---|---|---|
| 1 | 専用デスクトップアプリ | 管理・可視化UI、各プロセス同梱 | **Tauri**（Rust＋WebView） | Electron比で約25倍小・省メモリ・起動高速。sidecarでローカルLLMを同梱しやすい。代替: Electron |
| 2 | オーケストレーション＋Claude連携 | ルータ／実行ループ／検証ゲート／エスカレーション | **Claude Agent SDK**（Python・TS）＋自作ゲート、**MCP** | subagentは最終出力のみ親へ返る＝トークン節約＆機密境界。自社ツールはin-process MCPで接続 |
| 3 | 機密ゲートウェイ | 検出・可逆トークナイズ・復元・ポリシー・監査 | **Microsoft Presidio**（可逆匿名化） | 置換→送信→session IDで復元の“privacy proxy”型。顧客名・案件名は独自recognizer＋ローカルLLMのNERで補強 |
| 4 | ローカルLLM | 機密分類・一次回答・コード生成 | **Ollama / llama.cpp** ＋ **Qwen3.6** ／ **GLM-5.1**（コード） | 24GB VRAMで30B級が現実的な分岐点。小型: Gemma3 27B・Phi-4 14B。コード特化はDevstral・MiniMax M3も候補 |
| 5 | 記憶層（RAG） | 埋め込み・横断検索・メタデータ絞り込み | **sqlite-vec**（同期親和）／ **LanceDB**（大規模・組込） | 埋め込みは bge-m3 / nomic-embed をローカル実行。試作はChroma。フィルタ重視ならQdrant |
| 6 | サーバレス同期 | P2P・CRDT・E2E暗号・選択同期 | **Iroh**（P2P）＋ **Automerge**（CRDT） | RustなのでTauriと同居しやすい。Yjs/Loroも候補。権限は機密度ラベルと連動 |

> **構成の一貫性**：Tauri / Iroh / Automerge が同じ Rust 系、記憶は sqlite-vec（SQLite）、ゲートウェイとエージェントは Python（Presidio・Agent SDK）の sidecar。役割ごとにプロセスを分けつつ言語が揃い、配布も sidecar 同梱で完結します。

---

## 5. 境界をまたぐ受け渡し契約

| 方向 | 渡すもの | 渡さないもの |
|---|---|---|
| ローカル → Claude | トークナイズ済み仕様、蒸留した関連文脈、タスク指示、匿名化スキーマ | 実顧客名・金額・個人情報・APIキー・生コーパス |
| Claude → ローカル | 計画・構成案、推論／難所の解、プレースホルダ入りコード・文面 | （機密は元から渡していないので戻りも無し） |
| ローカル内（復元） | session ID でプレースホルダ→実値、実行・テスト、最終成果物の組み立て | **復元マッピングは一切外に出さない** |

---

## 6. 設計論点・リスク（共同開発で詰める）

- **鍵管理とメンバー離脱時の失効**：サーバレスP2Pで最難関。誰がどの鍵を持ち、離脱時にどう無効化するか。
- **文書タスクの検証はソフト**：決定的でないため、ルーブリック＋自己整合＋Claude安価レビューの設計が品質を左右。
- **復元マッピングの厳格なローカル隔離**：ここが漏れると匿名化の意味が全て崩れる。
- **ルータのしきい値は保守側に**：過剰escalateを許容してでも誤自己処理を避ける。
- **ローカルモデル選定 × ハードウェア**：24GB VRAMが30B級の現実的な分岐点。配布先の最低スペックを先に決める。
- **コードリポジトリ自体が機密**：Claudeに見せるdiffの範囲・匿名化方針を明文化。
- **機密度ラベルの粒度と運用**：取り込み時の自動付与＋人手補正のワークフロー。

---

## 7. 構築ロードマップ（フェーズ）

| フェーズ | 内容 | 達成される価値 |
|---|---|---|
| **0** | 記憶層＋ローカルRAG＋Tauri土台 | 「セキュア情報を一瞬で引き出す」最低限が立つ |
| **1** | 機密ゲートウェイ（Presidio＋送信プレビュー＋監査ログ） | Claudeに安全に渡せる／何が出るか可視化 |
| **2** | 制御ループ＋検証ゲート＋Claude連携（Agent SDK・MCP）＋エスカレーション | トークン分担が機能する |
| **3** | P2P E2E同期（Iroh＋Automerge）＋権限・鍵管理 | チームでサーバレス共有 |
| **4** | プラグイン機構・運用（鍵ローテ・バックアップ・利用分析） | 共同開発で継続拡張 |

---

## 付録：選定の裏取り（出典）

- ローカルLLM（2026の現況）: [Best Open Source Self-Hosted LLMs for Coding 2026 (Pinggy)](https://pinggy.io/blog/best_open_source_self_hosted_llms_for_coding/) ／ [Best Open-Source LLMs for Agentic Coding 2026 (MindStudio)](https://www.mindstudio.ai/blog/best-open-source-llms-agentic-coding-2026)
- CRDT／P2P同期: [Yjs vs Automerge vs Loro 2026 (PkgPulse)](https://www.pkgpulse.com/guides/yjs-vs-automerge-vs-loro-crdt-libraries-2026) ／ [CRDT + E2E encryption research notes (Kerkour)](https://kerkour.com/crdt-end-to-end-encryption-research-notes) ／ [The Wisdom of Iroh (LambdaClass)](https://blog.lambdaclass.com/the-wisdom-of-iroh/)
- Claude連携（Agent SDK / subagents / MCP）: [Agent SDK overview (Claude Code Docs)](https://code.claude.com/docs/en/agent-sdk/overview) ／ [Subagents in the SDK (Claude API Docs)](https://platform.claude.com/docs/en/agent-sdk/subagents)
- ベクトルDB: [Vector Database Comparison 2026 (4xxi)](https://4xxi.com/articles/vector-database-comparison/) ／ [sqlite-vec for local vector search (DEV)](https://dev.to/aairom/embedded-intelligence-how-sqlite-vec-delivers-fast-local-vector-search-for-ai-3dpb)
- 機密ゲートウェイ: [microsoft/presidio (GitHub)](https://github.com/microsoft/presidio) ／ [PII Shield: A Privacy Proxy for Every LLM Call (Microsoft)](https://techcommunity.microsoft.com/blog/azuredevcommunityblog/introducing-pii-shield-a-privacy-proxy-for-every-llm-call/4514726) ／ [Secure LLM Usage With Reversible Data Anonymization (DZone)](https://dzone.com/articles/llm-pii-anonymization-guide)
- デスクトップ枠組み: [Tauri vs Electron 2026 (tech-insider)](https://tech-insider.org/tauri-vs-electron-2026/) ／ [Why I Chose Tauri for a Local LLM App (codenote)](https://codenote.net/en/posts/tauri-cross-platform-app-with-local-llm/)
