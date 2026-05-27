# Premiere Pro 2026 / UXP API コマンドチェック表

調査日: 2026-05-19 JST  
用途: Premiere UXP プラグインを作る前に「その処理が UXP / Premiere DOM API でできるか」を先に確認するための逆引きメモ。

---

## 0. このMDの位置づけ

前回の `premiere_2026_uxp_api_research.md` は、公式リンク、開発環境、サンプル、移行情報の入口として使う。  
このファイルは、作業前に見る「APIコマンド索引」として使う。

Premiere UXP では大きく2種類のAPIを使い分ける。

| 系統 | require / 入口 | 役割 |
|---|---|---|
| Premiere DOM API | `const ppro = require("premierepro")` | Project / Sequence / Track / Clip / Marker / Export など、Premiere本体を操作する |
| UXP Core API | `require("uxp")`, `require("fs")`, `require("os")`, global `fetch` など | UI、ファイル、ネットワーク、Clipboard、OS、Storage、XMP などプラグイン基盤 |

重要:

- Premiere DOM の method は基本 `await` 前提。
- Property は同期的に読める設計だが、内部的には非同期性がある。
- `create*Action()` 系は undoable 操作用。`Project.lockedAccess()` / `Project.executeTransaction()` の扱いを先に確認する。
- API Reference では property / method ごとに Min Version を見る。
- 見つからない API は「UXP未対応」「CEP/ExtendScript資産のみ」「C++ SDK / Hybridが必要」の可能性がある。

---

## 1. 最初に見る順番

1. やりたいことを下の「逆引き表」で探す
2. 該当 class / method があるか見る
3. `Action` かどうか見る
4. `Min Version` を見る
5. manifest permission が必要か見る
6. 公式 sample に実装例があるか見る
7. なければ forum / known issues / API gap を見る

---

## 2. Premiere DOM API: よく使う入口

```js
/** @type {import('@adobe/premierepro').premierepro} */
const ppro = require("premierepro");

const project = await ppro.Project.getActiveProject();
const sequence = await project.getActiveSequence();
```

| 目的 | 主な API | メモ |
|---|---|---|
| アプリバージョンを見る | `ppro.Application.version` | 実行中 Premiere の version |
| Active Project を取る | `ppro.Project.getActiveProject()` | ほぼ全処理の入口 |
| Active Sequence を取る | `project.getActiveSequence()` | timeline 操作の入口 |
| Sequence 一覧を取る | `project.getSequences()` | project 内 sequence の取得 |
| Root bin を取る | `project.getRootItem()` | Project panel / bin 操作の入口 |

---

## 3. 逆引き: Project / ファイル / bin

| やりたいこと | API候補 | Action / Transaction | 注意 |
|---|---|---:|---|
| 新規プロジェクト作成 | `ppro.Project.createProject(path)` | No | static method |
| プロジェクトを開く | `ppro.Project.open(path, openProjectOptions)` | No | option class あり |
| プロジェクト保存 | `project.save()` | No | active project から |
| 別名保存 | `project.saveAs(path)` | No | path 指定 |
| ファイル読み込み | `project.importFiles(filePaths, suppressUI, targetBin, asNumberedStills)` | No | targetBin は `ProjectItem` |
| AE comp 読み込み | `project.importAEComps()` / `project.importAllAEComps()` | No | `.aep` path と bin |
| bin 作成 | `folderItem.createBinAction(name, makeUnique)` | Yes | `executeTransaction()` で実行 |
| smart bin 作成 | `folderItem.createSmartBinAction(name, searchQuery)` | Yes | query 設計が必要 |
| bin 内 item 一覧 | `folderItem.getItems()` | No | child `ProjectItem[]` |
| item 移動 | `folderItem.createMoveItemAction(item, newParent)` | Yes | undoable |
| item 削除 | `folderItem.createRemoveItemAction(item)` | Yes | undoable |
| item 名前変更 | `projectItem.createSetNameAction(inName)` | Yes | undoable |
| color label 変更 | `projectItem.createSetColorLabelAction(index)` | Yes | undoable |

---

## 4. 逆引き: Clip / Media / Proxy

| やりたいこと | API候補 | Action / Transaction | 注意 |
|---|---|---:|---|
| `ProjectItem` を clip として扱う | `ppro.ClipProjectItem.cast(projectItem)` | No | cast できるか前提確認 |
| media path 取得 | `clipProjectItem.getMediaFilePath()` | No | offline時の挙動確認 |
| media path 変更 | `clipProjectItem.changeMediaFilePath(newPath, overrideCompatibilityCheck)` | No | Not undoable |
| proxy 付与 | `clipProjectItem.attachProxy(mediaPath, isHiRes, inMakeAlternateLinkInTeamProjects)` | No | Not undoable |
| proxy path 取得 | `clipProjectItem.getProxyPath()` | No | proxy がなければ注意 |
| proxy 有無 | `clipProjectItem.hasProxy()` | No | boolean |
| offline 判定 | `clipProjectItem.isOffline()` | No | relink系の前処理 |
| media refresh | `clipProjectItem.refreshMedia()` | No | media 表示更新 |
| Footage Interpretation 取得 | `clipProjectItem.getFootageInterpretation()` | No | frame rate / PAR 等 |
| Footage Interpretation 設定 | `clipProjectItem.createSetFootageInterpretationAction()` | Yes | undoable |
| in / out 設定 | `clipProjectItem.createSetInPointAction()` / `createSetOutPointAction()` / `createSetInOutPointsAction()` | Yes | mediaType と TickTime |
| frame rate override | `clipProjectItem.createSetOverrideFrameRateAction(value)` | Yes | conform系 |
| scale to frame | `clipProjectItem.createSetScaleToFrameSizeAction()` | Yes | clip item 側 |

---

## 5. 逆引き: Sequence / Timeline

| やりたいこと | API候補 | Action / Transaction | 注意 |
|---|---|---:|---|
| sequence 作成 | `project.createSequence(name, presetPath)` | No | `presetPath` は deprecated。`createSequenceWithPresetPath()` が推奨表記に出ることあり |
| media から sequence 作成 | `project.createSequenceFromMedia(name, clipProjectItems, targetBin)` | No | clip item 配列 |
| sequence 削除 | `project.deleteSequence(sequence)` | No | 事前確認推奨 |
| sequence を開く | `project.openSequence(sequence)` | No | UI側で開く |
| active sequence を設定 | `project.setActiveSequence(sequence)` | No | UI状態に依存 |
| in point 設定 | `sequence.createSetInPointAction(tickTime)` | Yes | undoable |
| out point 設定 | `sequence.createSetOutPointAction(tickTime)` | Yes | undoable |
| zero point 設定 | `sequence.createSetZeroPointAction(tickTime)` | Yes | undoable |
| sequence settings 取得 | `sequence.getSettings()` | No | `SequenceSettings` |
| sequence settings 設定 | `sequence.createSetSettingsAction(sequenceSettings)` | Yes | undoable |
| player position 取得 | `sequence.getPlayerPosition()` | No | TickTime |
| player position 設定 | `sequence.setPlayerPosition(positionTime)` | No | 再生ヘッド移動 |
| selection 取得 | `sequence.getSelection()` | No | `TrackItemSelection` |
| selection 設定 | `sequence.setSelection(trackItemSelection)` | No | 選択制御 |
| selection clear | `sequence.clearSelection()` | No | timeline selection |
| subsequence 作成 | `sequence.createSubsequence(ignoreTrackTargeting)` | No | track targeting に注意 |

---

## 6. 逆引き: Track / TrackItem

| やりたいこと | API候補 | Action / Transaction | 注意 |
|---|---|---:|---|
| video track 数 | `sequence.getVideoTrackCount()` | No | number |
| audio track 数 | `sequence.getAudioTrackCount()` | No | number |
| caption track 数 | `sequence.getCaptionTrackCount()` | No | caption 周辺はAPI gapも要確認 |
| video track 取得 | `sequence.getVideoTrack(trackIndex)` | No | `VideoTrack` |
| audio track 取得 | `sequence.getAudioTrack(trackIndex)` | No | `AudioTrack` |
| track item 一覧 | `videoTrack.getTrackItems(trackItemType, includeEmptyTrackItems)` | No | `VideoClipTrackItem[]` |
| audio item 一覧 | `audioTrack.getTrackItems(trackItemType, includeEmptyTrackItems)` | No | `AudioClipTrackItem[]` |
| track mute 取得 | `track.isMuted()` | No | video / audio ともあり |
| track mute 設定 | `track.setMute(mute)` | No | lock系は別途確認 |
| clip 名取得 | `trackItem.getName()` | No | display name |
| clip start / end | `trackItem.getStartTime()` / `getEndTime()` | No | sequence time |
| clip in / out | `trackItem.getInPoint()` / `getOutPoint()` | No | project item基準 |
| clip duration | `trackItem.getDuration()` | No | TickTime |
| clip 移動 | `trackItem.createMoveAction(tickTime)` | Yes | undoable |
| clip start / end 設定 | `trackItem.createSetStartAction()` / `createSetEndAction()` | Yes | undoable |
| clip in / out 設定 | `trackItem.createSetInPointAction()` / `createSetOutPointAction()` | Yes | undoable |
| clip 有効/無効 | `trackItem.createSetDisabledAction(disabled)` | Yes | undoable |
| adjustment layer 判定 | `trackItem.isAdjustmentLayer()` | No | video clip item |
| speed 取得 | `trackItem.getSpeed()` | No | speed変更APIは別途確認 |

---

## 7. 逆引き: Marker

| やりたいこと | API候補 | Action / Transaction | 注意 |
|---|---|---:|---|
| marker owner 取得 | `ppro.Markers.getMarkers(sequenceOrClipProjectItem)` | No | sequence / clip project item |
| marker 一覧 | `markers.getMarkers(filters)` | No | type filter 可 |
| marker 追加 | `markers.createAddMarkerAction(name, markerType, startTime, duration, comments)` | Yes | undoable |
| marker 移動 | `markers.createMoveMarkerAction(marker, tickTime)` | Yes | undoable |
| marker 削除 | `markers.createRemoveMarkerAction(marker)` | Yes | undoable |
| marker 名変更 | `marker.createSetNameAction(name)` | Yes | undoable |
| marker comment変更 | `marker.createSetCommentsAction(comments)` | Yes | undoable |
| marker duration変更 | `marker.createSetDurationAction(tickTime)` | Yes | undoable |
| marker color変更 | `marker.createSetColorByIndexAction(colorIndex)` | Yes | undoable |
| marker 情報取得 | `marker.getName()` / `getComments()` / `getStart()` / `getDuration()` / `getType()` | No | export前によく使う |

---

## 8. 逆引き: Metadata / XMP

| やりたいこと | API候補 | Action / Transaction | 注意 |
|---|---|---:|---|
| project metadata 取得 | `ppro.Metadata.getProjectMetadata(projectItem)` | No | string |
| project column metadata 取得 | `ppro.Metadata.getProjectColumnsMetadata(projectItem)` | No | string |
| XMP metadata 取得 | `ppro.Metadata.getXMPMetadata(projectItem)` | No | string |
| project metadata 設定 | `ppro.Metadata.createSetProjectMetadataAction(projectItem, metadata, updatedFields)` | Yes | undoable |
| XMP metadata 設定 | `ppro.Metadata.createSetXMPMetadataAction(projectItem, metadata)` | Yes | undoable |
| metadata schema 追加 | `ppro.Metadata.addPropertyToProjectMetadataSchema(name, label, type)` | No | project schema |
| panel metadata 取得/設定 | `getProjectPanelMetadata()` / `setProjectPanelMetadata(metadata)` | No | panel column系 |

---

## 9. 逆引き: Effect / Transition / Keyframe

| やりたいこと | API候補 | Action / Transaction | 注意 |
|---|---|---:|---|
| video effect matchName 一覧 | `ppro.VideoFilterFactory.getMatchNames()` | No | display name だけに頼らない |
| video effect display name 一覧 | `ppro.VideoFilterFactory.getDisplayNames()` | No | UI表示名 |
| video effect component 作成 | `ppro.VideoFilterFactory.createComponent(matchName)` | No | 例: `PR.ADBE Solarize`, `AE.ADBE Mosaic` |
| audio effect display name 一覧 | `ppro.AudioFilterFactory.getDisplayNames()` | No | audio側 |
| audio effect component 作成 | `ppro.AudioFilterFactory.createComponentByDisplayName(displayName, audioClipTrackItem)` | No | trackItem 依存 |
| component chain 取得 | `trackItem.getComponentChain()` | No | video / audio で class が違う |
| component 追加 | `componentChain.createAppendComponentAction(component)` | Yes | undoable |
| component 挿入 | `componentChain.createInsertComponentAction(component, index)` | Yes | undoable |
| component 削除 | `componentChain.createRemoveComponentAction(component)` | Yes | undoable |
| component 数 | `componentChain.getComponentCount()` | No | index走査 |
| component param 数 | `component.getParamCount()` | No | effectごとに違う |
| component param 取得 | `component.getParam(paramIndex)` | No | 0-based |
| param 値取得 | `componentParam.getValueAtTime(time)` | No | number/string/boolean/PointF/Color |
| param 値設定 | `componentParam.createSetValueAction(keyframe, safeForPlayback)` | Yes | undoable |
| keyframe 作成 | `componentParam.createKeyframe(value)` | No | value型に注意 |
| keyframe 追加 | `componentParam.createAddKeyframeAction(keyframe)` | Yes | undoable |
| keyframe 削除 | `componentParam.createRemoveKeyframeAction(time, updateUI)` | Yes | undoable |
| time varying設定 | `componentParam.createSetTimeVaryingAction(boolean)` | Yes | keyframe前に必要なことが多い |
| transition matchName一覧 | `ppro.TransitionFactory.getVideoTransitionMatchNames()` | No | video transition |
| video transition作成 | `ppro.TransitionFactory.createVideoTransition(matchName)` | No | transition object |
| transition追加 | `videoClipTrackItem.createAddVideoTransitionAction(transition, options)` | Yes | start/end 指定あり |
| transition削除 | `videoClipTrackItem.createRemoveVideoTransitionAction(position)` | Yes | start/end |

---

## 10. 逆引き: Export / Still / ProjectConverter

| やりたいこと | API候補 | Action / Transaction | 注意 |
|---|---|---:|---|
| AME有無 | `encoderManager.isAMEInstalled` | No | property |
| EncoderManager 取得 | `ppro.EncoderManager.getManager()` | No | exportの入口 |
| preset の拡張子確認 | `ppro.EncoderManager.getExportFileExtension(sequence, presetFilePath)` | No | preset file path |
| sequence export | `encoderManager.exportSequence(sequence, exportType, outputFile, presetFile, exportFull)` | No | immediate / AME queue 等 |
| file encode | `encoderManager.encodeFile(filePath, outputFile, presetFile, inPoint, outPoint, workArea, removeUponCompletion, startQueueImmediately)` | No | AME |
| project item encode | `encoderManager.encodeProjectItem(clipProjectItem, outputFile, presetFile, workArea, removeUponCompletion, startQueueImmediately)` | No | AME |
| frame書き出し | `ppro.Exporter.exportSequenceFrame(sequence, time, filename, filepath, width, height)` | No | bmp/dpx/gif/jpg/exr/png/tga/tif |
| FCPXML export | `ppro.ProjectConverter.exportAsFinalCutProXML(sequence, outputFilePath, suppressUI)` | No | interchange |
| OTIO export | `ppro.ProjectConverter.exportAsOpenTimelineIO(sequence, outputFilePath, suppressUI)` | No | turnover / pipeline向け |

---

## 11. UXP Core API: プラグイン基盤側

| やりたいこと | API候補 | require / global | manifest permission |
|---|---|---|---|
| UIを作る | HTML DOM / Spectrum UXP | global DOM | entrypoints / manifest |
| Panel / command登録 | `require("uxp").entrypoints.setup()` | `uxp` | manifest entrypoints |
| ファイルを選ぶ | `uxp.storage.localFileSystem.getFileForOpening()` | `uxp` | filesystem permission |
| ファイル保存先を選ぶ | `getFileForSaving()` | `uxp` | filesystem permission |
| plugin内保存 | localStorage / sessionStorage / SecureStorage | global / `uxp` | secure storageはUXP側確認 |
| 外部API通信 | `fetch`, `XMLHttpRequest`, `WebSocket` | global | network permission |
| Clipboard | Clipboard API | global / UXP | panel-less plugin は known issue あり |
| OS情報 | `require("os")` | `os` | 基本なし |
| shell / 外部プロセス | `require("uxp").shell` | `uxp` | permission確認 |
| XMP操作 | `require("uxp").xmp` 系 | `uxp` | XMP API確認 |

---

## 12. 実装前チェックリスト

```md
## API確認メモ

- やりたいこと:
- Premiere DOM API:
- UXP Core API:
- Class / Method:
- Min Version:
- `await` 必要:
- `Action` / transaction 必要:
- manifest permission:
- 公式 sample:
- Known Issues / Forum gap:
- macOS / Windows 差:
- 実機確認 version:
```

---

## 13. 判断ルール

| 状態 | 判断 |
|---|---|
| API Referenceにmethodがある | まずUXPで実装候補 |
| methodが`create*Action()` | transaction / lockedAccess の設計を先に作る |
| UXP Coreにある | manifest permission と known issues を見る |
| 公式 sampleにある | ほぼ最短ルート。sampleから写経して検証 |
| docsにはあるがsampleがない | 小さく検証 plugin を作る |
| docsにないがExtendScriptにはある | UXP API gap の可能性。forum検索 |
| 高負荷・native SDK・codec・MLが必要 | UXP Hybrid / C++ SDK を検討 |
| GPU effect / transition 本体を作る | Premiere C++ SDK 側を確認 |

---

## 14. ソース

- Premiere API Reference: https://developer.adobe.com/premiere-pro/uxp/ppro-reference/
- Understanding UXP APIs: https://developer.adobe.com/premiere-pro/uxp/resources/fundamentals/apis/
- UXP JavaScript Reference: https://developer.adobe.com/premiere-pro/uxp/uxp-api/reference-js/
- Known Issues: https://developer.adobe.com/premiere-pro/uxp/uxp-api/known-issues
- Changelog: https://developer.adobe.com/premiere-pro/uxp/changelog/
- TypeScript Support: https://developer.adobe.com/premiere-pro/uxp/resources/fundamentals/typescript-support/
- ESLint Support: https://developer.adobe.com/premiere-pro/uxp/resources/fundamentals/eslint-support/
- AdobeDocs repo: https://github.com/AdobeDocs/uxp-premiere-pro
- Samples: https://github.com/AdobeDocs/uxp-premiere-pro-samples

---

## 15. 前回MDに足すなら

前回MDの `5. Premiere DOM API Reference: class / event 一覧` の直後に、このファイルの `2〜13` を入れると、
リンク集ではなく「開発前のAPIチェック表」として使いやすくなる。
