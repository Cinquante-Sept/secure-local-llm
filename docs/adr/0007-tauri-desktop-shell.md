# 0007. デスクトップ殻に Tauri 2（vs Electron）

- Status: accepted
- Date: 2026-06-29
- Deciders: Cinquante-Sept

## Context

ローカル LLM で VRAM／RAM が逼迫する環境で動く、専用デスクトップアプリが必要。

## Decision

Tauri 2（Rust 殻＋WebView）を採用する。sidecar で Python／Ollama を同梱し、Rust 基盤（同期・暗号）と同居させる。

## Consequences

- Electron 比で省メモリ・小サイズ・高速起動。Rust 一貫の構成になる。
- Windows では WebView2 ＋ MSVC Build Tools が前提。WebView 差異の検証が要る。

## Alternatives considered

- Electron：メモリが重く、ローカル LLM 併用に不利。却下。
