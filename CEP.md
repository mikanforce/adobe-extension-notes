# CEP (Common Extensibility Platform)

Adobe の旧世代拡張フレームワーク。現在は UXP への移行が推奨されており、将来的に廃止予定。

## 概要

- Chromium Embedded Framework (CEF) ベースの Web 技術で UI を構築
- ホストアプリ（Photoshop など）との通信には `CSInterface.js` を使用
- ホスト側のスクリプト実行には **ExtendScript**（`.jsx`）を使用
- JavaScript は ES5 相当（ExtendScript 側）

## 対応アプリ

- Photoshop
- Illustrator
- InDesign
- Premiere Pro
- After Effects
- Animate
- Audition、など

## ディレクトリ構成

```
my-extension/
├── CSXS/
│   └── manifest.xml       # 拡張の定義ファイル
├── index.html             # パネル UI
├── js/
│   ├── main.js            # UI 側ロジック（CSInterface 呼び出し）
│   └── CSInterface.js     # Adobe 提供のブリッジライブラリ
└── jsx/
    └── hostScript.jsx     # ExtendScript（ホストアプリ操作）
```

## manifest.xml の基本構造

```xml
<?xml version="1.0" encoding="UTF-8"?>
<ExtensionManifest Version="7.0" ExtensionBundleId="com.example.myplugin">
  <ExtensionList>
    <Extension Id="com.example.myplugin.panel" Version="1.0.0"/>
  </ExtensionList>
  <ExecutionEnvironment>
    <HostList>
      <Host Name="PHXS" Version="[22.0,99.9]"/>  <!-- Photoshop -->
    </HostList>
    <LocaleList>
      <Locale Code="All"/>
    </LocaleList>
    <RequiredRuntimeList>
      <RequiredRuntime Name="CSXS" Version="11.0"/>
    </RequiredRuntimeList>
  </ExecutionEnvironment>
  <DispatchInfoList>
    <Extension Id="com.example.myplugin.panel">
      <DispatchInfo>
        <Resources>
          <MainPath>./index.html</MainPath>
          <ScriptPath>./jsx/hostScript.jsx</ScriptPath>
        </Resources>
        <Lifecycle>
          <AutoVisible>true</AutoVisible>
        </Lifecycle>
        <UI>
          <Type>Panel</Type>
          <Menu>My Plugin</Menu>
          <Geometry>
            <Size><Height>300</Height><Width>200</Width></Size>
          </Geometry>
        </UI>
      </DispatchInfo>
    </Extension>
  </DispatchInfoList>
</ExtensionManifest>
```

## CSInterface 主要 API

```js
const csInterface = new CSInterface();

// ExtendScript を実行して結果を受け取る
csInterface.evalScript('app.documents.length', (result) => {
  console.log('ドキュメント数:', result);
});

// パネルの色をホストアプリに合わせる
csInterface.addEventListener(CSInterface.THEME_COLOR_CHANGED_EVENT, () => {
  const hostEnv = csInterface.getHostEnvironment();
  // テーマ反映処理
});

// 拡張のバージョン取得
const ext = csInterface.getExtensionID();
```

## ExtendScript の基本

```jsx
// Photoshop のアクティブドキュメント名を返す
function getDocumentName() {
  if (app.documents.length === 0) return "なし";
  return app.activeDocument.name;
}
getDocumentName(); // evalScript の戻り値は関数の最終評価値
```

## デバッグ方法

1. `%APPDATA%\Adobe\CEP\extensions`（Windows）または `~/Library/Application Support/Adobe/CEP/extensions`（Mac）に配置
2. `PlayerDebugMode` レジストリ/plist を `1` に設定して署名チェックを無効化
3. Chrome DevTools で `localhost:<ポート番号>` に接続（ポートは manifest.xml で指定）

```xml
<!-- manifest.xml にデバッグポートを追加 -->
<CEFCommandLine>
  <Parameter>--enable-nodejs</Parameter>
  <Parameter>--mixed-context</Parameter>
</CEFCommandLine>
```

デバッグポートは `.debug` ファイルで指定：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<ExtensionList>
  <Extension Id="com.example.myplugin.panel">
    <HostList>
      <Host Name="PHXS" Port="8088"/>
    </HostList>
  </Extension>
</ExtensionList>
```

## 注意点・ハマりどころ

- ExtendScript は ES5 相当。`const` / `let` / `arrow function` 等は使えない
- UI 側 JS と ExtendScript 側は別プロセス。直接変数は共有できない
- `evalScript` の戻り値は常に **文字列**。オブジェクトは `JSON.stringify` で渡す必要あり
- ZXP（署名付き ZIP）でパッケージ化して配布。未署名の場合はデバッグモード必須

## 参考リンク

- [CEP Resources（GitHub）](https://github.com/Adobe-CEP/CEP-Resources)
- [CSInterface.js（GitHub）](https://github.com/Adobe-CEP/CEP-Resources/tree/master/CEP_11.x)
