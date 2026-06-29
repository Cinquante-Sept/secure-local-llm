# 0009. ローカルモデル選定（専用 VRAM 8–12GB）

- Status: accepted
- Date: 2026-06-29
- Deciders: Cinquante-Sept

## Context

メンバーの GPU は専用 VRAM 8〜12GB（RTX 5070／3070 Ti）。常用モデルはこの範囲に収める必要がある。

## Decision

汎用／指揮＝Qwen3（8B／14B）、コード＝Qwen2.5-Coder（7B／14B）、多言語・マルチモーダル＝Gemma 4（E4B／12B）、埋め込み＝BGE-M3。Q4_K_M 既定、生成系はスワップ運用・埋め込みのみ常駐。重い処理は Claude へ。

## Consequences

- 8GB を最低ラインに、全員が動かせる。
- 大型 MoE（active が小さくても VRAM は総パラメータ分）はエスカレーション専用。

## Alternatives considered

- 24GB 級（Llama 4 Scout・Devstral Small 等）を常用：VRAM 不足で載らない。却下。
