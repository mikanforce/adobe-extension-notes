# Premiere 2026 / UXP API 調査リンク集

調査日: 2026-05-19（JST）  
対象: Adobe Premiere / Premiere Pro 2026 系、UXP、Premiere DOM API、UXP Core API、Hybrid Plugin、C++ SDK、CEP / ExtendScript 移行情報

> 目的: Premiere 2026 で拡張・自動化・プラグイン開発を始めるための入口を、公式ドキュメント中心に Markdown で整理する。

---

## 1. まず結論

Premiere の拡張 API は、2026 年時点で次の構成で見るのがわかりやすい。

| 区分 | 使うもの | 主な用途 | 状態 |
|---|---|---|---|
| 新規パネル / コマンド | **UXP Plugins** | HTML / CSS / JavaScript でパネル、コマンド、ダイアログを作る | Premiere v25.6 以降の本流 |
| Premiere 操作 | **Premiere DOM API** | Project、Sequence、Track、Clip、Marker、Export、Effects などを操作 | UXP から `require("premierepro")` で利用 |
| UXP 共通機能 | **UXP Core APIs** | UI、ファイル、ネットワーク、Clipboard、Shell、OS、XMP、Storage など | Adobe アプリ共通の UXP API |
| 重い処理 / ネイティブ連携 | **UXP Hybrid Plugins** | C++ `.uxpaddon` を UXP から `require()` する | Premiere v26.2 で正式対応 |
| 低レベルプラグイン | **Premiere C++ SDK** | Importer、Exporter、GPU Effect、Transition、Control Surface など | 既存 SDK 系。UXP Hybrid とは別系統 |
| 旧パネル / 旧スクリプト | **CEP + ExtendScript** | 既存ワークフロー、旧 API 資産 | 移行対象。ExtendScript は 2026-09 までサポート予定とされている |

---

## 2. バージョン状況

| Premiere バージョン | API / 開発関連のポイント | 参照 |
|---|---|---|
| v25.2.0 | UXP in Premiere の初期 Public Beta。2024-12-04 リリース | [UXP Changelog](https://developer.adobe.com/premiere-pro/uxp/changelog/) |
| v25.6.0 | Premiere の UXP extensibility が正式リリース。Premiere API Reference が v25.6 に更新 | [UXP Changelog](https://developer.adobe.com/premiere-pro/uxp/changelog/) |
| v25.6 | Premiere v25.6 には UXP v8.1 が含まれる例として記載 | [Understanding UXP APIs](https://developer.adobe.com/premiere-pro/uxp/resources/fundamentals/apis/) |
| v26.0 | Premiere 2026 系。C++ SDK 側は WinARM-native plugin 対応 | [C++ SDK What’s New](https://ppro-plugins.docsforadobe.dev/intro/whats-new/) |
| v26.2 | UXP Hybrid Plugins が正式対応。C++ native addon `.uxpaddon` を UXP plugin から利用可能 | [UXP Hybrid Plugins](https://developer.adobe.com/premiere-pro/uxp/plugins/hybrid-plugins/) |
| v26.2.2 | 2026-05-05 時点のデスクトップ版リリースノート上の最新安定修正 | [Premiere desktop release notes](https://helpx.adobe.com/premiere/desktop/whats-new/release-notes.html) |

---

## 3. 公式ドキュメント入口

### Adobe Developer / Premiere

| 内容 | リンク | メモ |
|---|---|---|
| Premiere API 開発トップ | https://developer.adobe.com/premiere-pro/ | UXP、C++ SDK、CEP Panels の入口 |
| Premiere UXP API | https://developer.adobe.com/premiere-pro/uxp/ | 2026 時点の最重要入口 |
| Premiere & UXP 概要 | https://developer.adobe.com/premiere-pro/uxp/introduction/ | UXP は ES6 / ECMAScript 2015 ベース。ただしブラウザそのものではない |
| UXP Changelog | https://developer.adobe.com/premiere-pro/uxp/changelog/ | v25.2 beta、v25.6 正式、v26.2 Hybrid 対応の履歴 |
| Build your first UXP plugin | https://developer.adobe.com/premiere-pro/uxp/plugins/ | UDT で最初の plugin を作るチュートリアル |
| Plugin Concepts | https://developer.adobe.com/premiere-pro/uxp/plugins/concepts/ | manifest、entrypoints、panels、commands、Hybrid の概念 |
| Plugin Tutorials | https://developer.adobe.com/premiere-pro/uxp/plugins/tutorials/ | UDT、lifecycle hooks、commands、multiple panels、modal dialogs など |
| Code Recipes | https://developer.adobe.com/premiere-pro/uxp/resources/recipes/ | filesystem、network、external processes、clipboard、debugging など |
| FAQ | https://developer.adobe.com/premiere-pro/uxp/resources/faq/ | Developer Mode、UDT 接続、SWC、配布、DSA など |
| Starters and Samples | https://developer.adobe.com/premiere-pro/uxp/resources/starters-samples/ | 公式サンプル repo、UDT templates、Hybrid SDK |
| Distribution Overview | https://developer.adobe.com/premiere-pro/uxp/plugins/distribution/overview/ | Marketplace / direct distribution / `.ccx` package |

---

## 4. UXP API と Premiere DOM API の関係

### UXP Core APIs

UXP Core APIs は、Premiere 以外の UXP 対応 Adobe アプリでも使われる共通 API。UI、ファイル、ネットワーク、Clipboard、OS 情報、Shell、XMP、Storage などを担当する。

入口:

- https://developer.adobe.com/premiere-pro/uxp/uxp-api/
- https://developer.adobe.com/premiere-pro/uxp/uxp-api/reference-js/
- https://developer.adobe.com/premiere-pro/uxp/uxp-api/reference-css/
- https://developer.adobe.com/premiere-pro/uxp/uxp-api/reference-html/
- https://developer.adobe.com/premiere-pro/uxp/uxp-api/reference-spectrum/
- https://developer.adobe.com/premiere-pro/uxp/uxp-api/known-issues

代表的な読み込み例:

```js
const uxp = require("uxp");
const fs = require("fs");
const os = require("os");
```

### Premiere DOM APIs

Premiere DOM API は、Premiere の Project / Sequence / Track / Clip / Marker などを操作するための API。UXP plugin から次のように読み込む。

```js
const app = require("premierepro");

const project = await app.Project.getActiveProject();
const sequence = await project.getActiveSequence();
```

入口:

- https://developer.adobe.com/premiere-pro/uxp/ppro-reference/

注意点:

- ExtendScript / CEP の Premiere 呼び出しは同期的だった。
- UXP の method call は非同期で、Premiere UI thread をブロックしない。
- UXP DOM API の properties は移行しやすいよう同期的に扱える設計だが、内部的には非同期性を持つ。

---

## 5. Premiere DOM API Reference: class / event 一覧

公式 `reference-ppro.js` から見える Premiere DOM API の主なクラス。

### Classes

- AddTransitionOptions
- AppPreference
- Application
- AudioClipTrackItem
- AudioComponentChain
- AudioFilterFactory
- AudioTrack
- CaptionTrack
- ClipProjectItem
- Color
- Component
- ComponentParam
- CompoundAction
- EncoderManager
- Exporter
- FolderItem
- FootageInterpretation
- FrameRate
- Guid
- IngestSettings
- Keyframe
- Marker
- Markers
- Media
- Metadata
- PRProduction
- PointF
- PointKeyframe
- Project
- OpenProjectOptions
- CloseProjectOptions
- ProjectColorSettings
- ProjectConverter
- ProjectItem
- ProjectItemSelection
- ProjectSettings
- ProjectUtils
- Properties
- RectF
- ScratchDiskSettings
- Sequence
- SequenceEditor
- SequenceSettings
- SequenceUtils
- SourceMonitor
- TextSegments
- TickTime
- TimeDisplay
- TrackItemSelection
- TransitionFactory
- UniqueSerializeable
- Utils
- VideoClipTrackItem
- VideoComponentChain
- VideoFilterFactory
- VideoTrack
- EventManager
- Transcript

### Constants / Events

- Constants
- OperationCompleteEvent
- ProjectClosedEvent
- ProjectEvent

参照:

- https://developer.adobe.com/premiere-pro/uxp/ppro-reference/
- https://github.com/AdobeDocs/uxp-premiere-pro/raw/refs/heads/main/reference-ppro.js

---

## 6. UXP Core JavaScript API Reference: 大分類

公式 `reference-js.js` から見える UXP Core API の主な大分類。

### Global Members

- Crypto
- Data Transfers
  - Blob
  - Clipboard
  - XMLHttpRequest
  - WebSocket
  - fetch
  - FormData
  - Headers
  - Request
  - Response
- Data Storage
  - LocalStorage
  - SessionStorage
- HTML Events
  - BaseUIEvent
  - CloseEvent
  - DragEvent
  - Event
  - EventTarget
  - GestureEvent
  - KeyboardEvent
  - MessageEvent
  - PointerEvent
  - ProgressEvent
  - ErrorEvent
- HTML DOM
  - DOMTokenList
  - ClassList
  - AbortController
  - AbortSignal
  - alert / confirm / prompt
  - Attr
  - CanvasGradient
  - CanvasRenderingContext2D
  - CharacterData
  - Comment
  - CustomElementRegistry
  - Document
  - DocumentFragment
  - Element
  - HTMLCollection
  - IntersectionObserver
  - IntersectionObserverEntry
  - NamedNodeMap
  - Node
  - NodeFilter
  - NodeList
  - Path2D
  - ResizeObserver
  - ResizeObserverEntry
  - ResizeObserverSize
  - ShadowRoot
  - Text
  - TreeWalker
- HTML Elements
  - HTMLAnchorElement
  - HTMLBodyElement
  - HTMLButtonElement
  - HTMLCanvasElement
  - HTMLDialogElement
  - HTMLElement
  - HTMLHeadElement
  - HTMLHtmlElement
  - HTMLImageElement
  - HTMLInputElement
  - HTMLLabelElement
  - HTMLLinkElement
  - HTMLMenuElement
  - HTMLMenuItemElement
  - HTMLOptionElement
  - HTMLProgressElement
  - HTMLScriptElement
  - HTMLSelectElement
  - HTMLSlotElement
  - HTMLStyleElement
  - HTMLTemplateElement
  - HTMLTextAreaElement
  - HTMLVideoElement
  - HTMLWebViewElement
- ImageBlob
- Path
- Streams
  - ReadableStream
  - TransformStream
  - WritableStream など

### Modules

- fs
- os
- uxp
  - Entry Points
  - Persistent File Storage
  - Plugin Manager
  - Key-Value Storage / SecureStorage
  - Versions
  - Host Information
  - shell
  - User Information
  - XMP

参照:

- https://developer.adobe.com/premiere-pro/uxp/uxp-api/reference-js/
- https://github.com/AdobeDocs/uxp-premiere-pro/raw/refs/heads/main/reference-js.js

---

## 7. 開発環境と最初の手順

### 必須・推奨ツール

| ツール | 目安 | メモ |
|---|---:|---|
| Premiere | v25.6 以降 | 公式チュートリアルの最低条件 |
| UXP Developer Tool | v2.2 以降 | Creative Cloud Desktop から入手 |
| Code Editor | VS Code / Cursor など | JS / TS / HTML / CSS 編集 |
| Node.js | LTS 18 以降 | 公式サンプル repo の build / TypeScript 用 |

参照:

- https://developer.adobe.com/premiere-pro/uxp/plugins/
- https://github.com/AdobeDocs/uxp-premiere-pro-samples

### Developer Mode

Premiere 側で Developer Mode を有効化する。

```text
Settings → Plugins → Enable developer mode → Premiere を再起動
```

### UDT での流れ

```text
1. Premiere を起動
2. UXP Developer Tool を起動
3. Create Plugin または Add Plugin
4. manifest.json を選択
5. Load / Load & Watch
6. Window → UXP Plugins から表示
```

---

## 8. TypeScript / JSDoc / ESLint

### TypeScript 型定義

Premiere DOM API の型定義は `@adobe/premierepro` として提供される。

```bash
npm install -D @adobe/premierepro
npm install -D @adobe/premierepro@beta
```

JavaScript でも JSDoc で補完を効かせられる。

```js
/** @type {import('@adobe/premierepro').premierepro} */
const ppro = require("premierepro");
```

参照:

- https://developer.adobe.com/premiere-pro/uxp/resources/fundamentals/typescript-support/
- https://www.npmjs.com/package/@adobe/premierepro

### ESLint

Premiere UXP DOM API 用の ESLint plugin は `@adobe/eslint-plugin-premierepro`。

```bash
npm install -D eslint @eslint/js @adobe/eslint-plugin-premierepro @adobe/premierepro
```

TypeScript + type-aware linting の場合:

```bash
npm install -D eslint @eslint/js typescript-eslint @adobe/eslint-plugin-premierepro @adobe/premierepro
```

主にチェックできる内容:

- `Project.lockedAccess()` / `Project.executeTransaction()` の中で action を作る
- `addAction()` を transaction 内で実行する
- lock / transaction callback 内で async 処理をしない
- `Action` instance を lock scope 外へ逃がさない

参照:

- https://developer.adobe.com/premiere-pro/uxp/resources/fundamentals/eslint-support/
- https://github.com/adobe/eslint-plugin-premierepro

---

## 9. 公式サンプル

公式サンプル repo:

- https://github.com/AdobeDocs/uxp-premiere-pro-samples

### サンプル一覧

| サンプル | 用途 | Stack | Build |
|---|---|---|---|
| `premiere-api` | Project、Sequence、Marker、Metadata、Effects、Transitions、Keyframes、Source Monitor、Import / Export、Encoder、Transcripts、AAF / FCPXML / OTIO 変換などを広く試す reference panel | TypeScript | 必要 |
| `metadata-handler` | Project Item metadata 管理、batch update、metadata export、clip marker export。映画・TVの turnover 系に近い | JavaScript | 不要 |
| `oauth-workflow-sample` | OAuth 2.0 authorization-code flow。Dropbox 連携例。local Node.js server あり | JavaScript + Node server | server のみ |

おすすめ順:

1. API 調査 → `premiere-api`
2. 実務パネルの作り方 → `metadata-handler`
3. 外部サービス認証 → `oauth-workflow-sample`

---

## 10. UXP Hybrid Plugins

Premiere v26.2 から正式対応。UXP plugin の JavaScript / HTML / CSS に、C++ native addon `.uxpaddon` を組み合わせる方式。

入口:

- https://developer.adobe.com/premiere-pro/uxp/plugins/hybrid-plugins/
- https://developer.adobe.com/premiere-pro/uxp/plugins/hybrid-plugins/build
- https://developer.adobe.com/premiere-pro/uxp/plugins/hybrid-plugins/faq
- https://blog.developer.adobe.com/en/publish/2026/04/uxp-hybrid-plugins-now-available-for-premiere

### 向いている用途

- frame-level pixel analysis
- custom waveform processing
- audio DSP
- OpenCV / TensorFlow Lite / proprietary codecs などの既存 C++ library 利用
- 大量 XMP / metadata 処理
- hardware SDK / platform-specific API 連携

### 最低要件

| Component | Minimum |
|---|---:|
| Premiere | 26.2 |
| UXP Developer Tool | 2.2 |
| Creative Cloud Desktop | 5.10 |

### JS 側からの読み込み

```js
const addon = require("sample-uxp-addon.uxpaddon");
const result = addon.first_function();
```

### manifest の要点

```json
{
  "manifestVersion": 6,
  "host": {
    "app": "premierepro",
    "minVersion": "25.6.0"
  },
  "addon": {
    "name": "sample-uxp-addon.uxpaddon"
  },
  "requiredPermissions": {
    "enableAddon": true
  }
}
```

### 配置

```text
root/
├── manifest.json
├── main.js
├── mac/
│   ├── x64/
│   │   └── sample-uxp-addon.uxpaddon
│   └── arm64/
│       └── sample-uxp-addon.uxpaddon
└── win/
    └── x64/
        └── sample-uxp-addon.uxpaddon
```

注意:

- Marketplace 配布では macOS arm64、macOS x64、Windows x64 の全アーキテクチャ対応が要求される。
- macOS の `.uxpaddon` は Apple Developer ID で code sign / notarize が必要。
- SDK の template plugin は code signed ではないため、macOS で警告が出ることがある。
- Debug build の Windows `.uxpaddon` は Visual Studio debug runtimes 依存で clean machine で読み込めないことがある。配布は Release build。

---

## 11. Premiere C++ SDK

UXP Hybrid とは別に、従来の Premiere Pro C++ SDK もある。Importer、Exporter、Export Controller、Transmitters、Video Filters、GPU Effects & Transitions、AE Transition Extensions、Control Surfaces などの低レベル連携向け。

入口:

- https://ppro-plugins.docsforadobe.dev/
- https://ppro-plugins.docsforadobe.dev/intro/sdk-audience/
- https://ppro-plugins.docsforadobe.dev/intro/whats-new/
- https://developer.adobe.com/premiere-pro/

### 2026 時点の開発環境

| OS | 要件 |
|---|---|
| Windows | Microsoft Visual Studio 2022 LTSC 17.12 |
| macOS | Xcode 16.2 on macOS 15.7.1 or later |

### v26.0 SDK update

- WinARM-native plugins に対応
- Premiere 内部ビルドで使う header に合わせて更新

---

## 12. CEP / ExtendScript との関係

### ExtendScript

ExtendScript API は長年の資産があり、Project、metadata、export / render など広く操作できる。ただし、3rd party scripting は UXP に移行したという扱い。

入口:

- https://ppro-scripting.docsforadobe.dev/
- https://ppro-scripting.docsforadobe.dev/introduction/extendscript-overview/
- https://ppro-scripting.docsforadobe.dev/introduction/how-to-execute-scripts/

2025-11 の Scripting Guide では、ExtendScript-based integrations は 2026-09 まで維持予定と記載されている。

### CEP

CEP Panels は従来型の HTML / CSS / JS extension。Premiere 開発トップには CEP Panels も掲載されているが、新規開発の本流は UXP。

参照:

- https://developer.adobe.com/premiere-pro/
- https://github.com/Adobe-CEP/Samples/tree/master/PProPanel

### UXP と CEP の混在について

Creative Cloud Developer Forums では、Adobe 側から「CEP/UXP hybrid はない」と回答されている。既存 CEP の一部だけを UXP に差し替えるような構成は基本的に期待しない方がよい。

参照:

- https://forums.creativeclouddeveloper.com/t/uxp-vs-cep/9643

---

## 13. 既知の注意点・移行リスク

### UXP はブラウザではない

UXP は HTML / CSS / JavaScript を使えるが、標準ブラウザそのものではない。未対応の DOM / CSS / HTML 機能がある。

参照:

- https://developer.adobe.com/premiere-pro/uxp/introduction/
- https://developer.adobe.com/premiere-pro/uxp/uxp-api/known-issues

### 既知の制限例

公式 Known Issues から特に開発に効くもの:

- Drag and Drop は現在未対応
- `keypress` は未対応
- CSS transitions / animations は未対応
- `<input type="file">` は未対応
- `<input type="color">` は未対応
- HTML5 input validation は未対応
- SVG は単純な icon 向け。複雑な SVG は崩れる可能性あり
- `uxpshowpanel` / `uxphidepanel` 系イベントには制限あり
- XHR は cookie 未対応
- secure WebSocket の self-signed certificate は macOS で不可

### Premiere UXP の API gap

コミュニティでは CEP から UXP への移行で不足している API / 実装しづらい機能が継続的に報告されている。

参照:

- https://forums.creativeclouddeveloper.com/t/premierepro-migrating-from-cep-to-uxp-community-api-gap-issue-summary/11373
- https://forums.creativeclouddeveloper.com/c/uxp-for-premiere-pro/105

よく見る論点:

- Caption track まわり
- Drag and Drop
- timeline 操作の細部
- MOGRT parameter
- clip primitive / keyframe easing
- panel focus / show hide events
- export / encoder 周辺の挙動差

---

## 14. 配布

### UXP の配布先

| 配布方法 | 向いているケース | メモ |
|---|---|---|
| Creative Cloud Marketplace | 広く配布したい | Adobe review / approval が必要 |
| Direct Distribution | 社内 / enterprise / 独自販売 | review なし。自社サイト、GitHub、third-party store など |
| Enterprise distribution | 社内ツール | 組織内配布向け |

Package format は `.ccx`。

参照:

- https://developer.adobe.com/premiere-pro/uxp/plugins/distribution/overview/

---

## 15. 調査テンプレート

個別 API を調べるときは、この表で追うと漏れにくい。

| 調査項目 | 記入例 |
|---|---|
| やりたいこと | 例: 選択 clip に video effect を追加 |
| UXP / Premiere DOM API | `VideoComponentChain` / `VideoFilterFactory` など |
| 公式 reference URL | `https://developer.adobe.com/premiere-pro/uxp/ppro-reference/...` |
| サンプル | `uxp-premiere-pro-samples/sample-panels/premiere-api` |
| 最低 Premiere version | 例: 25.6 / 26.2 |
| async / transaction 要否 | `await` / `Project.lockedAccess()` / `executeTransaction()` |
| manifest permission | 例: network, filesystem, enableAddon |
| 代替 API | CEP / ExtendScript / C++ SDK / Hybrid |
| リスク | Known issue、forum gap、OS差、Marketplace審査 |
| 確認結果 | 動作確認した Premiere version、mac / win、UDT version |

---

## 16. 現場向けユースケース別の入口

| やりたいこと | 最初に見る場所 |
|---|---|
| メタデータ管理パネル | `metadata-handler` sample |
| API を広く触りたい | `premiere-api` sample |
| マーカー / clip 情報の export | `premiere-api` / `metadata-handler` |
| OTIO / FCPXML / AAF 連携 | `premiere-api` sample、`ProjectConverter` |
| 外部 API / Airtable / Dropbox 連携 | UXP Network recipe、`oauth-workflow-sample` |
| local server / OAuth | `oauth-workflow-sample` |
| 重いメディア解析 | UXP Hybrid Plugin |
| GPU effect / transition | Premiere C++ SDK |
| 既存 CEP 資産の維持 | ExtendScript Guide、PProPanel sample |
| Marketplace 配布 | Distribution Overview |

---

## 17. 重要リンク集

### 公式 Adobe

- Premiere Developer Top  
  https://developer.adobe.com/premiere-pro/
- Premiere UXP API  
  https://developer.adobe.com/premiere-pro/uxp/
- Introduction  
  https://developer.adobe.com/premiere-pro/uxp/introduction/
- Changelog  
  https://developer.adobe.com/premiere-pro/uxp/changelog/
- First UXP Plugin  
  https://developer.adobe.com/premiere-pro/uxp/plugins/
- Plugin Concepts  
  https://developer.adobe.com/premiere-pro/uxp/plugins/concepts/
- Tutorials  
  https://developer.adobe.com/premiere-pro/uxp/plugins/tutorials/
- Understanding UXP APIs  
  https://developer.adobe.com/premiere-pro/uxp/resources/fundamentals/apis/
- Premiere DOM API Reference  
  https://developer.adobe.com/premiere-pro/uxp/ppro-reference/
- UXP API Reference  
  https://developer.adobe.com/premiere-pro/uxp/uxp-api/
- JavaScript Reference  
  https://developer.adobe.com/premiere-pro/uxp/uxp-api/reference-js/
- CSS Reference  
  https://developer.adobe.com/premiere-pro/uxp/uxp-api/reference-css/
- HTML Reference  
  https://developer.adobe.com/premiere-pro/uxp/uxp-api/reference-html/
- Spectrum UXP Reference  
  https://developer.adobe.com/premiere-pro/uxp/uxp-api/reference-spectrum/
- Known Issues  
  https://developer.adobe.com/premiere-pro/uxp/uxp-api/known-issues
- TypeScript Support  
  https://developer.adobe.com/premiere-pro/uxp/resources/fundamentals/typescript-support/
- ESLint Support  
  https://developer.adobe.com/premiere-pro/uxp/resources/fundamentals/eslint-support/
- Recipes  
  https://developer.adobe.com/premiere-pro/uxp/resources/recipes/
- Starters and Samples  
  https://developer.adobe.com/premiere-pro/uxp/resources/starters-samples/
- Hybrid Plugins  
  https://developer.adobe.com/premiere-pro/uxp/plugins/hybrid-plugins/
- Building Hybrid Plugins  
  https://developer.adobe.com/premiere-pro/uxp/plugins/hybrid-plugins/build
- Hybrid Plugins FAQ  
  https://developer.adobe.com/premiere-pro/uxp/plugins/hybrid-plugins/faq
- Distribution  
  https://developer.adobe.com/premiere-pro/uxp/plugins/distribution/overview/
- Developer Console  
  https://developer.adobe.com/developer-console/
- Premiere release notes  
  https://helpx.adobe.com/premiere/desktop/whats-new/release-notes.html

### Adobe Blog

- UXP Arrives in Premiere: A New Era for Plugin Development  
  https://blog.developer.adobe.com/en/publish/2025/12/uxp-arrives-in-premiere-a-new-era-for-plugin-development
- UXP-Hybrid Plugins Now Available for Premiere  
  https://blog.developer.adobe.com/en/publish/2026/04/uxp-hybrid-plugins-now-available-for-premiere

### GitHub / npm

- AdobeDocs / UXP Premiere docs repo  
  https://github.com/AdobeDocs/uxp-premiere-pro
- `reference-ppro.js`  
  https://github.com/AdobeDocs/uxp-premiere-pro/raw/refs/heads/main/reference-ppro.js
- `reference-js.js`  
  https://github.com/AdobeDocs/uxp-premiere-pro/raw/refs/heads/main/reference-js.js
- Premiere UXP samples  
  https://github.com/AdobeDocs/uxp-premiere-pro-samples
- Adobe CEP samples / PProPanel  
  https://github.com/Adobe-CEP/Samples/tree/master/PProPanel
- `@adobe/premierepro`  
  https://www.npmjs.com/package/@adobe/premierepro
- `@adobe/eslint-plugin-premierepro`  
  https://github.com/adobe/eslint-plugin-premierepro

### Community / Forum

- Creative Cloud Developer Forums: Premiere Pro category  
  https://forums.creativeclouddeveloper.com/c/uxp-for-premiere-pro/105
- UXP vs CEP  
  https://forums.creativeclouddeveloper.com/t/uxp-vs-cep/9643
- CEP → UXP API gap summary  
  https://forums.creativeclouddeveloper.com/t/premierepro-migrating-from-cep-to-uxp-community-api-gap-issue-summary/11373
- UXP Plugins in Premiere 2026: The CEP Migration Clock Is Ticking / Hyper Brew  
  https://hyperbrew.co/blog/uxp-plugins-in-premiere-2026/

### ExtendScript / C++ SDK

- Premiere Pro Scripting Guide  
  https://ppro-scripting.docsforadobe.dev/
- ExtendScript Overview  
  https://ppro-scripting.docsforadobe.dev/introduction/extendscript-overview/
- How to Execute ExtendScript  
  https://ppro-scripting.docsforadobe.dev/introduction/how-to-execute-scripts/
- Premiere Pro C++ SDK Guide  
  https://ppro-plugins.docsforadobe.dev/
- C++ SDK Audience  
  https://ppro-plugins.docsforadobe.dev/intro/sdk-audience/
- C++ SDK What’s New  
  https://ppro-plugins.docsforadobe.dev/intro/whats-new/

### 日本語メモ

- Premiere Proのスクリプト、エクステンション、UXP、開発情報まとめ  
  https://note.com/884tak/n/n513b53acb180

---

## 18. 次にやるとよいこと

1. `uxp-premiere-pro-samples` を clone する
2. `premiere-api` sample を UDT で読み込む
3. 自分のやりたい処理を `Project / Sequence / TrackItem / EncoderManager / ProjectConverter / Metadata` あたりに分解する
4. UXP API Reference と sample の該当コードを照合する
5. 動かない / 見つからない API は Creative Cloud Developer Forums の Premiere category で検索
6. 既存 CEP / ExtendScript でしかできない部分を棚卸し
7. 重い処理や OS native 連携が必要なら UXP Hybrid Plugin / C++ SDK を検討

---

## 19. 最小スターター

```bash
git clone https://github.com/AdobeDocs/uxp-premiere-pro-samples.git
cd uxp-premiere-pro-samples
```

TypeScript 補完:

```bash
npm install -D @adobe/premierepro
```

ESLint:

```bash
npm install -D eslint @eslint/js @adobe/eslint-plugin-premierepro @adobe/premierepro
```

Premiere 側:

```text
Settings → Plugins → Enable developer mode → restart
```

UDT:

```text
Add Plugin → manifest.json → Load & Watch
```

---

## 20. メモ

Premiere 2026 で新規に作るなら、基本は UXP。  
ただし、既存 CEP の全機能がそのまま UXP で置き換わるとは限らないため、API gap の確認は必須。  
実務ツールは「UXP でできる部分」「まだ CEP / ExtendScript を維持する部分」「C++ / Hybrid が必要な部分」に分けるのが安全。
