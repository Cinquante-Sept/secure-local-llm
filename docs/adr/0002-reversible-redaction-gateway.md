# 0002. 可逆リダクションゲートウェイ（Presidio）

- Status: accepted
- Date: 2026-06-29
- Deciders: Cinquante-Sept

## Context

Claude へ渡す前に機密を伏せる必要があるが、単純マスクだと回答が伏字だらけで使えない。

## Decision

Microsoft Presidio を用い、検出 → **可逆トークナイズ**（実値 ↔ 安定プレースホルダ）→ 送信 → **手元で復元**、というラウンドトリップにする。顧客名・案件名は独自 recognizer ＋ローカル LLM の NER で補強。

## Consequences

- Claude はプレースホルダ上で推論でき、結果を実値に戻せる。
- 復元表の安全な管理が必須になる（ADR-0006）。

## Alternatives considered

- 不可逆マスク（既存ゲートウェイの多く）：回答が使いづらい。却下。
