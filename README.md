# Adobe Extension メモ

Adobe 拡張機能開発（CEP / UXP）の個人メモです。

## ファイル構成

| ファイル | 内容 |
|---|---|
| [CEP.md](CEP.md) | Common Extensibility Platform のメモ |
| [premiere/UXP_API_research.md](premiere/UXP_API_research.md) | Premiere 2026 / UXP API 調査リンク集 |
| [premiere/UXP_API_checklist.md](premiere/UXP_API_checklist.md) | Premiere UXP API コマンドチェック表（逆引き） |

## CEP vs UXP 早見表

| 項目 | CEP | UXP |
|---|---|---|
| 世代 | レガシー（旧世代） | モダン（新世代） |
| レンダリング | Chromium Embedded Framework (CEF) | ネイティブエンジン |
| スクリプト | ExtendScript (.jsx) | JavaScript / TypeScript |
| ホスト通信 | `CSInterface.js` 経由 | UXP API 直接呼び出し |
| UI フレームワーク | HTML / CSS / JS | HTML / CSS / JS + React 対応 |
| デバッグ | Chrome DevTools（リモート） | UXP Developer Tools (UDT) |
| 設定ファイル | `CSXS/manifest.xml` | `manifest.json` |
| 今後の方針 | 廃止予定（Deprecated） | 推奨・移行先 |
