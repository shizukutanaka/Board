# Board — 機能地図 (FEATURE-MAP)

この文書は、曖昧なバグ報告を担当者が UI から再現し、実装へ辿り着くための地図である。
値は `lane/board-featuremap` 作成時点のコード実測に基づく。実装に無い機能は書いていない。

## 計測範囲・前提

- 実測基点: `b5448f79c3e5f98c707043fc4d2bdb5436504694` (作業開始時 HEAD)
- 主要対象: `index.html` 10,567 行 / `electron/main.js` 75 行 / `README.md` / `test.mjs`
- `index.html` 静的マークアップ実測: button 59、input 8、textarea 4、canvas 3、一意な `id` 91
- ツールボタン実測: `select`, `hand`, `pen`, `marker`, `rect`, `ellipse`, `diamond`, `arrow`, `line`, `text`, `sticky`, `frame`, `eraser`、末尾に選択へ戻る `select`
- `test.mjs` 内を `FEATURE-MAP` で検索し、ファイル存在を固定するテストが無いことを確認済み
- ブラウザ実機操作はしていない。UI 操作は DOM / イベントハンドラ / メニュー生成コードから逆引きした
- 表中の `⌘` は実装上 `_mod(e)` により macOS では Meta、それ以外では Ctrl を意味する
- コンテキストメニュー項目は静的な要素 id を持たず、`UI.openCtxMenu` が `ctx*` / `ctxAlign*` などの i18n キーから動的生成する

---

## 1. 画面・領域の全体図

Board は単一 HTML アプリで、通常は一つのボード画面だけを持つ。モーダルやメニューは同一画面に重なる。

| 画面・領域 | 利用者から見えるもの | UI での到達方法 | 主な識別子 |
|---|---|---|---|
| アプリ全体 | 白背景またはダークテーマの全画面ボード | `index.html` を開く / Electron 起動 | `#app`, `body`, `<main>` 相当の全体レイアウト |
| 描画キャンバス | 図形そのものを描く下層 canvas | 常時表示 | `#c`, `canvas`, `state.shapes`, `draw`, `drawShape` |
| オーバーレイ canvas | 選択枠、ハンドル、ドラフト、レーザー等 | 常時 `#c` 上に重なる | `#ov`, `ov`, `drawOverlay` |
| ミニマップ canvas | 全体図と現在 viewport | `M`、ctx「ミニマップ」 | `#minimap`, `#minimapWrap`, `Minimap`, `UI.toggleMinimap` |
| ツールバー | 左側の丸いツールボタン群 | 常時表示。クリックまたはツールキー | `.toolbar`, `.tool`, `data-tool`, `KEYMAP`, `pickTool` |
| トップバー | 文書名・Undo/Redo・プレゼン・共有・書き出し等 | 画面上部に常時表示 | `.topbar`, `#docName`, `#btnUndo`, `#btnRedo`, `#btnPresent`, `#btnShare`, `#btnExport`, `#btnExportMenu`, `#btnInstall`, `#btnLang`, `#btnTheme`, `#btnHelp` |
| スタイルパネル | 線色・塗り・太さ・線種・不透明度 | 描画ツール選択時に表示。選択/手のひら/消しゴム/スポイトでは隠れる | `#stylePanel`, `#rngSize`, `#sizeVal`, `#rngOpacity`, `#opacVal`, `data-stroke`, `data-fill`, `data-dash` |
| ズームコントロール | - / % / + / Fit | 画面右下に常時表示 | `#btnZoomOut`, `#zoomVal`, `#btnZoomIn`, `#btnFit`, `zoomBy`, `zoomReset`, `fitToContent` |
| ページバー | ページタブ、追加・複製・削除 | ページが存在する場合のみステータスバー内に表示 | `#pgBar`, `#pgTabs`, `#pgPrev`, `#pgNext`, `#pgAdd`, `#pgDup`, `#pgDel`, `#pgName` |
| コンテキストメニュー | 右クリック / 長押しで出る動作メニュー | canvas 上で右クリック、タッチ長押し | `#ctx`, `UI.openCtxMenu`, `UI.closeCtxMenu` |
| 書き出しメニュー | PNG/SVG/PDF/.board/Excalidraw/drawio/読込 | トップバー `v` (シェブロン) ボタン | `#btnExportMenu`, `openExportMenu`, `#fileImport` |
| 共有モーダル | URL 共有と直接ピア接続 | トップバー「共有」 | `#share`, `#shareUrl`, `#shareEnc`, `#shareCopyBtn`, `UI.openShare`, `UI.closeShare` |
| ヘルプモーダル | ショートカット一覧 | `?` またはトップバー `?` | `#help`, `#helpGrid`, `#helpClose`, `UI.toggleHelp`, `UI.fillHelp` |
| 検索ボックス | 図形テキスト検索入力 | `⌘F`、ctx「検索」 | `#sqinput` (wire 内で動的生成), `toggleSq`, `_setSq` |
| ステータスバー | 座標・個数・保存状態・選択寸法・接続 | 画面下部に常時表示 | `.statusbar`, `#sXY`, `#sCount`, `#sSaved`, `#sVer`, `#sSel`, `#sConn`, `#sDot` |
| トースト | 操作結果・警告の短命通知 | 操作後に自動表示 | `#toasts`, `_tst`, `_oT`, `_wT` |
| スクリーンリーダー live region | 操作結果の音声通知 | DOM 内に常時存在、視覚非表示 | `#sr`, `_ann` |
| 図形 DOM ミラー | SR 向け図形一覧 | 視覚非表示。Tab 巡回や SR ナビゲーション用 | `#shapeMirror`, `#shapeMirrorList`, `MIRROR_MAX` |
| テキスト編集オーバーレイ | canvas 上に重なる textarea/input | テキスト作成・ダブルクリック・Enter | `.text-overlay`, `openTextEditor`, `openLabelEditor`, `_openLabelEditorFor`, `_cxO` |
| プレゼン overlay | 全画面プレゼン操作層 | `⇧P` / `⌘Enter` / トップバー | `#presOverlay` (動的生成), `Presentation.enter`, `Presentation.leave` |
| ファイル入力 | ファイル読込ピッカー | 書き出しメニュー「読み込み」、ドロップ/ペーストの代替 | `#fileImport` |

---

## 2. ツールと図形作成

ツールボタンは `data-tool` を持ち、キー割当は `KEYMAP` に定義される。図形 factory は `_smk(type, props)` に集約される。

| 機能 | UI での到達方法 | ショートカット | 識別子・実測挙動 |
|---|---|---|---|
| 選択ツール | ツールバー先頭のカーソル icon | `V` | `select`, `data-tool="select"`。図形クリック、ドラッグ移動、マーキー、ハンドル操作の中心 |
| 手のひら / パン | ツールバーの手 icon | `H`、Space 長押しで一時切替 | `hand`, `pickTool('hand', true)`, `window._prevTool`。Space keyup で元ツールへ戻る |
| ペン | ツールバー pen icon | `P` | `pen`, `beginPen`。自由曲線。ズーム適応 RDP・予測インク等の最適化あり |
| マーカー | ツールバー marker icon | `K` | `marker`。`beginPen` を共有し、shape type は `pen`、描画フラグ `hl=1` + `size=8` + `opacity=0.4` のマーカー stroke |
| 矩形 | ツールバー rect icon | `R` | `rect`, `beginRectLike`, `endRectLike`。クリックだけなら既定サイズで stamp |
| 楕円 | ツールバー ellipse icon | `O` | `ellipse`, `beginRectLike` 系 |
| ダイヤ | ツールバー diamond icon | `D` | `diamond` (ADR-0061)。ボックス型図形 |
| 矢印 | ツールバー arrow icon | `A` | `arrow`。ドラッグで両端点、クリック-click の線分入力にも対応 |
| 直線 | ツールバー line icon | `L` | `line`。`ptr.lineClick` による click-click 入力を持つ |
| テキスト | ツールバー text icon | `T` | `text`, `beginText`, `openTextEditor`。クリック位置に textarea を出して入力 |
| 付箋 | ツールバー sticky icon | `N` | `sticky`, `_stk(s)`。黄色系カード。色巡回やテキスト変換は ctx から |
| フレーム | ツールバー frame icon | `F` | `frame`, `_frm(s)`。中の図形を member として扱い、移動・複製・削除に追従 |
| 消しゴム | ツールバー eraser icon | `E` | `eraser`, `eraseAt`, `flushErase`。ドラッグで触れた図形を削除 |
| スポイト | キーボードのみ | `I` | `eyedropper`, `pickTool(..., true)`。ツールバーには無い。クリックで図形スタイルを取得すると元ツールに戻る |
| 中央に図形作成 | キャンバス focus 時 | `Enter` | `createShapeKbd`。現在のツールに応じて viewport 中央へ作成 |
| 画像挿入 | 画像ファイルをドロップ / 貼付 / 読込 | なし | `image`, `_imgImportFile`, `IMG_IMPORT_MAX_DIM` (2048)。2048px 超過は縮退、大きすぎる画像は拒否 |
| テキスト挿入 | プレーンテキストを貼付 | `⌘V` (OS clipboard) | `_textCascade` / paste handler。プレーンテキストは `_smk('text')` でテキスト図形化 |
| 表データ挿入 | 表計算由来 TSV を貼付 | `⌘V` | TSV 判定ロジック。セルを付箋グリッドへ変換 |

---

## 3. 選択・移動・変形・編集

| 機能 | UI での到達方法 | ショートカット | 識別子・実測挙動 |
|---|---|---|---|
| 単一選択 | 選択ツールで図形クリック | なし | `pickTop`, `_ss`, `_hasS`。ロック・非表示・別ページ図形は pointer path から除外される |
| 追加選択 / 選択解除 | Shift+クリック | Shift+クリック | 選択集合 `state.selection` / `_selIds` をトグル |
| マーキー選択 | 空白をドラッグ | なし | marquee 系。方向差あり: 一方は包含、逆方向は交差選択 |
| ラッソ選択 | Alt+ドラッグ | Alt+drag | lasso 系。フリーハンド領域で選択 |
| 図形巡回 | キャンバス focus 時 | `Tab` / `⇧Tab` | keyboard cycle。選択中図形を中央へ寄せる処理を含む |
| 全選択 | ctx「すべて選択」またはキー | `⌘A` | keydown 内の inline handler `_ss(_shV().map(s=>s.id))`, ctx key `ctxSelectAll` |
| 選択反転 | ctx「選択を反転」またはキー | `⌘⇧I` | `selectInverse` (ADR-0139)。ロック/非表示/別ページを除く |
| 同じ色を選択 | 単一選択して ctx「同色を選択」 | なし | `selectSamePaint`, ctx key `ctxSelectSame` (ADR-0104)。sticky は `color`、それ以外は `fill` を比較 |
| 同じ種類を選択 | 単一選択して ctx「同じ種類を選択」 | なし | `selectSameType`, ctx key `ctxSelectSameType` (ADR-0120) |
| 選択解除 / キャンセル | 空白クリック、Esc | `Esc` | `_scl`, `ptr.lineClick=false`, `_cancelPointerGesture` |
| ドラッグ移動 | 選択図形を drag | なし | `moveDelta`, `ptr.dragKind`, op `move`。フレーム member は `withFrameChildren` で追従 |
| オブジェクトスナップ/スマートガイド | 図形を drag または resize 中に自動 | なし | `objectSnap`, `resizeSnap`, `state.guides`。近傍図形の辺/中心へ吸着しガイド線を表示。grid snap 時や Alt では抑止される経路がある |
| 軸拘束移動 | Shift 押下で drag | Shift+drag | ADR-0066。支配軸のみ残し object snap はスキップ |
| キーボード移動 | 選択後 | 矢印キー、Shift で 10px | `nudgeSelection`。undo 時に選択状態も復元 |
| リサイズ | 選択枠の 8 ハンドルを drag | なし | `applyResize`, `resizeHandle`。単一・複数選択とも対応 |
| 比率保持リサイズ | Shift+ハンドル drag | Shift+drag | help key `resizeRatio` |
| 中心固定リサイズ | Alt+ハンドル drag | Alt+drag | help key `resizeCenter` |
| キーボードリサイズ | 選択後 | `⌥↑↓←→`、Shift で x10 | help key `kbdResize` |
| 回転 | 選択上部の回転ノブ drag | `,` / `.` で ±15°、`⇧R` で 90° | `doRotate`, rotation knob, ADR-0055/0057 |
| 複製 | ctx「複製」またはキー | `⌘D` | `doDuplicate`, `_placeCopies`。画像は blob 参照を再利用 |
| Alt ドラッグ複製 | Alt 押下で選択図形 drag | Alt+drag | ADR-0060。copy を先に作り move-drag へ入る |
| コピー / 貼付 / 切取 | ctx またはキー | `⌘C` / `⌘V` / `⌘X` | `doCopy`, `doPaste`, cut は keydown で `doCopy();doDelete()`, `state.clipboard` |
| 同じ位置に貼付 | ctx「同じ位置に貼り付け」 | `⌘⇧V` | paste-in-place 系。通常 paste は viewport 中央へ cascade する |
| 削除 | ctx「削除」またはキー | `Delete` / `Backspace` | `doDelete`, op `del` |
| 全消去 | ctx「全消去」 | なし | `doClearAll`, ctx key `ctxClear`。確認後、直前状態を `Persist.saveBackup` へ保存 |
| ロック切替 | ctx「ロック/解除」またはキー | `⌘⇧L` | `doLock`, `locked`, op `align` dir `lock` |
| すべて解除 | 空白右クリック→ctx「すべて解除」 | なし | `unlockAll`, ctx key `ctxUnlockAll` (ADR-0123) |
| 非表示 | 選択して ctx「非表示」またはキー | `⌘⇧H` | `hideSelection`, `visible=0` (ADR-0137) |
| すべて表示 | ctx「すべて表示」 | なし | `showAllShapes`, ctx key `ctxShowAll`。ページスコープ |
| z-order 一段移動 | ctx「前面へ/背面へ」またはキー | `]` / `[` | `doBringForward`, `doSendBackward`, `_zStep` |
| z-order 先頭/末尾 | ctx「最前面へ/最背面へ」またはキー | `⇧]` / `⇧[` | `doBringFront`, `doSendBack`, `_zCommit` |
| グループ化 | 複数選択して ctx またはキー | `⌘G` | `doGroup`, `groupId`, op `group` |
| グループ解除 | 選択して ctx またはキー | `⌘⇧G` | `doUngroup`, op `ungroup` |
| フレームで包む | 選択して ctx またはキー | `⌘⌥G` | `wrapInFrame` (ADR-0102), ctx key `ctxWrapFrame` |
| フレーム内容選択 | フレームを選択して ctx「内容を選択」 | なし | ctx key `ctxSelContents`。member 解決は frame helpers |
| フレームを内容に合わせる | フレームを選択して ctx | なし | ctx key `ctxFrameFit` |
| 整列 | 複数選択→ctxの整列項目 | なし | `doAlign`, ctx keys `ctxAlignLeft/CX/Right/Top/CY/Bottom` |
| 幅/高さ/サイズ合わせ | 複数選択→ctx | なし | ctx keys `ctxMatchW`, `ctxMatchH`, `ctxMatchWH` |
| 等間隔分布 | 複数選択→ctx | なし | ctx keys `ctxHSpace`, `ctxVSpace` |
| グリッドへ吸着 | 選択して ctx | なし | ctx key `ctxSnapGrid`, snap/grid helpers |
| 整列して整理 | 複数選択→ctx「Tidy up」 | なし | ctx key `ctxTidy` |
| 位置入替 | 2 つ選択→ctx | なし | ctx key `ctxSwap` |
| 左右/上下反転 | ctx またはキー | `⇧H` / `⇧V` | `doFlip`, `flipShape`, op `align` dir `flip` |
| ペン描画の整形 | ペン選択→ctx/キー | `⌥B` | `doBeautify`, `recognizeStroke` (ADR-0005)。矩形・楕円・直線に近い stroke のみ |
| 変換中ライブ寸法 | 移動/回転/リサイズ中に自動表示 | なし | `state.readout` (ADR-0064) |
| Alt 計測表示 | Alt 押下中に hover | Alt | `state.measure` (ADR-0151) |

---

## 4. スタイル指定

`#stylePanel` は新規図形の既定値を決め、選択中図形があるときは選択図形へも適用される。選択内容との同期は `_syncStylePanelIfChanged` → `_syncStylePanel` / ADR-0059。

| 機能 | UI での到達方法 | ショートカット | 識別子 |
|---|---|---|---|
| 線色 | style panel 上部の色 swatch | なし | `data-stroke`: `#0F172A`, `#DC2626`, `#F59E0B`, `#16A34A`, `#2563EB`, `#7C3AED`, `#00C4CC` |
| カスタム線色 | 線色 custom input | なし | i18n `customStroke`, `<input type="color">` 系 |
| 塗り色 | style panel の fill swatch | なし | `data-fill`: `null`, `#0F172A`, `#FEE2E2`, `#FEF3C7`, `#DCFCE7`, `#DBEAFE`, `#E6F9FA` |
| カスタム塗り色 | fill custom input | なし | i18n `customFill` |
| 線の太さ | range slider | なし | `#rngSize`, `#sizeVal`, shape prop `size` |
| 線種 | 実線/破線/点線ボタン | なし | `data-dash="0|1|2"`, shape prop `dash` |
| 不透明度 | range slider | 選択中は数字 `0`-`9` | `#rngOpacity`, `#opacVal`, shape prop `opacity` |
| 塗り↔線色交換 | キーボードのみ | `⇧X` | `swapFillStroke` (ADR-0166) |
| スタイルコピー | ctx またはキー | `⌥C` | ctx key `ctxCopyStyle`, style clipboard |
| スタイル貼付 | ctx またはキー | `⌥V` | ctx key `ctxPasteStyle` |
| スポイトで取得 | `I` 後に図形クリック | `I` | `eyedropper`, help key `eyedropDone` |
| 塗りスタイル | 対象を右クリック→ctx | なし | ctx key `ctxFillStyle`, prop `fstyle` (`solid/hatch/cross` 系) |
| 角丸切替 | 対象を右クリック→ctx | なし | ctx keys `ctxRrect`, `ctxCorner`, prop `r` |
| 影 | 対象を右クリック→ctx | なし | ctx key `ctxShadow`, shadow prop |
| 付箋色巡回 | 付箋右クリック→ctx | なし | ctx key `ctxStickyColor`, prop `color` |
| テキスト揃え | テキスト系右クリック→ctx | なし | ctx key `ctxTextAlign`, prop `align` |
| 縦揃え | テキスト系右クリック→ctx | なし | ctx key `ctxVAlign`, prop `valign` |
| 太字/斜体/下線/取消線 | テキスト編集中 | `⌘B` / `⌘I` / `⌘U` / `⌘⇧X` | editor keyboard handler、props `bold`, `italic`, `under`, `strike` |
| フォントサイズ変更 | テキスト/sticky/label 対象を選択してショートカット | `⌘⇧,` / `⌘⇧.` | `fontSizeStep`, prop `fontSize`, help key `fontSize` |
| 行間 | 対象右クリック→ctx | なし | ctx key `ctxLineH`, prop `lineH` |
| 字間 | 対象右クリック→ctx | なし | ctx key `ctxSpacing`, prop `spacing` |
| 折返し | 対象右クリック→ctx | なし | ctx key `ctxWrap` |
| 書体 | 対象右クリック→ctx | なし | ctx key `ctxFont`, font-family prop |
| テキスト↔付箋変換 | 対象右クリック→ctx | なし | ctx keys `ctxToText`, `ctxToSticky` |
| テキストに合わせる | 対象右クリック→ctx | なし | ctx key `ctxFitText` |

---

## 5. 線・矢印・コネクタ

`line` / `arrow` は単なる独立線にも、図形端点へ結合する connector にもなる。connector binding は `a` / `b` と `aF` / `bF` に保持される。

| 機能 | UI での到達方法 | ショートカット | 識別子・実測挙動 |
|---|---|---|---|
| 線/矢印を引く | ツール選択後 drag、または click-click | `L` / `A` | `line`, `arrow`, `ptr.lineClick` |
| 端点を図形へ結合 | 端を図形上で離す / 端点 handle を図形へ drag | なし | `_endPointBind`, `bindPreview`, props `a`, `b` (ADR-0065) |
| クイック接続 | 図形 hover 時の端/接続点から drag | なし | endpoint/connector hover helpers (`_ehov` 等) |
| 選択 2 図形を接続 | 2 つ選択→ctx「2図形をコネクタで接続」 | なし | `connectSelection`, ctx key `ctxConnect` (ADR-0140) |
| 固定アンカー結合 | Alt を押して端点を落とす / ctx | Alt+drop | help key `fixAnchor`, props `aF`, `bF` |
| アンカー固定/解除 | connector 右クリック→ctx | なし | ctx key `ctxPinAnchor` |
| 結合解除 | connector 右クリック→ctx | なし | ctx key `ctxUnbind` |
| エルボー (直角) | connector 右クリック→ctx | なし | ctx key `ctxElbow`, props `elbow`/`bend`, `_elbowPts` (ADR-0062) |
| 曲線 | connector 右クリック→ctx | なし | ctx key `ctxCurve`, prop `curve`, `_curveSegs` (ADR-0068) |
| ホップ | connector 右クリック→ctx | なし | ctx key `ctxHop`。交差を飛び越す表現 |
| ルートリセット | connector 右クリック→ctx | なし | ctx key `ctxRouteReset` |
| 方向反転 | connector 右クリック→ctx | なし | ctx key `ctxReverse` |
| 矢印ヘッド巡回 | connector 右クリック→ctx | なし | ctx key `ctxArrowHead`, prop `head` / `HEAD_STYLES` |
| 開始ヘッド巡回 | connector 右クリック→ctx | なし | ctx key `ctxStartHead`, prop `start` (ADR-0063) |
| 両端ヘッド | connector 右クリック→ctx | なし | ctx key `ctxBothEnds` |
| 矢印↔直線変換 | connector 右クリック→ctx | なし | ctx keys `ctxToArrow`, `ctxToLine` |
| 中間点/経路調整 | elbow/curve 上の制御点 drag | なし | waypoint/bend/cbend 系ジェスチャ (`way`, `bend`, `cbend`) |
| 中間点削除 | straight connector の waypoint を Alt+click | Alt+click | ADR-0141。`way` 配列から削除 |
| elbow trunk 中央リセット | elbow trunk を Alt+click | Alt+click | ADR-0143。`bend` を null へ |
| curve 自動弓なりへ戻す | curve apex を Alt+click | Alt+click | ADR-0144。`cbend` を null へ |
| connector label 中央へ戻す | label anchor を Alt+click | Alt+click | ADR-0145。`labelPos` を null へ |
| コネクタラベル | connector をダブルクリック / Enter | なし | `_openLabelEditorFor`, prop `label`, `labelPos` (ADR-0003) |
| ラベル位置調整 | label drag | なし | `labelPos` |

---

## 6. テキスト・リンク・検索

| 機能 | UI での到達方法 | ショートカット | 識別子 |
|---|---|---|---|
| テキスト作成 | `T` でクリック→入力 | `T` | `beginText`, `openTextEditor`, `.text-overlay` |
| 既存テキスト編集 | ダブルクリック、または選択して Enter | `Enter` | `_openLabelEditorFor` (ADR-0013), `editLabel` |
| 編集確定 | editor 外クリック / Enter 系 | `Esc` でキャンセル | `_syncTextFinalize`, `_cxO` |
| リンク設定 | 図形右クリック→ctx「リンクを設定…」 | なし | `setSelLink`, ctx key `ctxSetLink`, prop `link`。`http://` / `https://` のみ |
| リンクを開く | リンク付き図形右クリック→ctx | なし | `openSelLink`, ctx key `ctxOpenLink` |
| リンクを直接開く | リンク付き図形を modifier+click | macOS は `⌘+click`、他は `Ctrl+click` | pointerdown 内の platform 判定。`window.open(...,'noopener')`、失敗時 `popupBlocked` |
| リンクコピー | リンク付き図形右クリック→ctx | なし | ctx key `ctxCopyLink` |
| 図形検索 | `⌘F` または空白右クリック→ctx「検索」 | `⌘F` | `#sqinput`, `toggleSq`, `_setSq`, search match cache (ADR-0048) |
| 次/前の検索結果 | 検索 box 内 | `Enter` / `⇧Enter` | help key `searchNav` |
| 全マッチ選択 | 検索 box 内 | `⌘Enter` | i18n `selAllMatches` |

---

## 7. 表示・ビュー操作

| 機能 | UI での到達方法 | ショートカット | 識別子 |
|---|---|---|---|
| パン | hand tool で drag / Space 一時 hand / 中ボタン等 pointer 系 | `H`, Space | `hand`, viewport `x/y`, pan pixel blit (ADR-0028) |
| ズームイン/アウト | 右下 +/- ボタン、ctrl+wheel/pinch | `⌘+` / `⌘-` | `#btnZoomIn`, `#btnZoomOut`, `zoomBy` |
| ズーム 100% | ズーム百分率 click またはキー | `⌘0` | `#zoomVal`, `zoomReset`, i18n `zoomResetT` |
| 全体 fit | 右下 Fit ボタン、ctx、キー | `⇧1` | `#btnFit`, `fitToContent`, `_fitViewport` |
| 選択へズーム | 選択後キー | `⇧2` | `zoomToSelection` (ADR-0049) |
| グリッド表示 | ctx またはキー | `G` | `toggleGridView`, `state.showGrid` |
| スナップ | ctx またはキー | `⇧G` | `toggleSnapMode`, `state.snap` |
| ミニマップ表示 | ctx またはキー | `M` | `UI.toggleMinimap`, `state.showMinimap`, localStorage `board.minimap` |
| ミニマップ移動 | minimap click / drag scrub | なし | `#minimap`, ADR-0036 |
| テーマ切替 | トップバー theme icon | なし | `#btnTheme`, `THEME_KEY`, `UI.toggleTheme`。auto→light→dark→auto |
| 言語切替 | トップバー言語 icon | なし | `#btnLang`, `LANG_KEY`, `UI.toggleLang` / `toggleLang`, i18n `ja/en` |
| 更新通知 | SW controller 更新時に toast/action | なし | `_onSwUpdate`, `appUpdated` |

---

## 8. 複数ページ

ページ UI はページ機構が有効なボードでのみ現れる。無ページボードでは `#pgBar` が隠れており、通常の新規ボードに「最初のページ化」ボタンは常時表示されていない。draw.io 複数ページ取込、ページ付きボード/共有/同期などで pages が存在すると操作可能になる。

| 機能 | UI での到達方法 | ショートカット | 識別子・制約 |
|---|---|---|---|
| ページ切替 | ページ tab クリック | `PgUp` / `PgDn` | `switchPage`, `#pgTabs`, op/state `curPg` |
| ページ追加 | ページバー `+` | なし | `#pgAdd`, `_pgAdd`, op `pageAdd`。最大 64 ページ (`pgMax`) |
| ページ複製 | ページバー複製ボタン | なし | `#pgDup`, `_pgDup` (ADR-0651)。id/binding/group を remap |
| ページ削除 | ページバー削除ボタン | なし | `#pgDel`, op `pageDel`。確認 `pgDelQ`。最終ページ削除はガードあり |
| ページ名変更 | 現在ページ tab を再クリック、または鉛筆ボタン | なし | `#pgName`, `_pgRename`, op `pageName`。browser `prompt` を使用。wire/保存は 80 字 clamp (ADR-0772) |
| ページ内スコープ | clear/show-all/unlock-all/search など | なし | `_pgOk`, `_pgOn` により現在ページへスコープされる |
| ページ間 undo/redo 追従 | undo/redo 操作 | `⌘Z` / `⌘⇧Z` | ADR-0652。操作対象ページへ追従する |

---

## 9. プレゼンテーション

| 機能 | UI での到達方法 | ショートカット | 識別子・実測挙動 |
|---|---|---|---|
| プレゼン開始 | トップバー「プレゼン」 | `⇧P` / `⌘Enter` | `#btnPresent`, `Presentation.enter` |
| スライド移動 | プレゼン中キーのみ | `→` / `↓` / Space / `PgDn` で次、`←` / `↑` / `PgUp` で前、`Esc` で終了 | `Presentation` 内 closure `_goto` / nav handler。`_getFrames` は x 昇順、同 x は y 昇順。クリックはスライド送りに使われない |
| レーザーポインタ | プレゼン中に pointer を動かす | なし | `_laser`, overlay canvas に赤い発光ドット |
| 画面スリープ抑制 | プレゼン中自動 | なし | Wake Lock API 呼出 |
| プレゼン終了 | Esc 等 | `Esc` | `Presentation.leave`。通常編集ショートカットは抑止 |

---

## 10. ファイル入出力・クリップボード

### 10.1 エクスポート

到達方法は 2 系統ある。トップバーの `#btnExport` は直接 PNG、隣の `#btnExportMenu` は `openExportMenu` で全形式メニューを開く。選択図形限定の出力は図形右クリック ctx にある。

| 機能 | UI での到達方法 | ショートカット | 識別子・実測挙動 |
|---|---|---|---|
| PNG @2x | トップバー PNG または menu | `⌘E` | `exportPNG`, `#btnExport`。既定 2x、bbox auto-crop + 32px padding。対象は `_shV()` = 現在ページの可視図形 |
| PNG @1x | export menu | なし | ctx/menu key `ctxExportPNG1x` |
| PNG @4x | export menu | なし | ctx/menu key `ctxExportPNG4x` |
| 可視領域 PNG | export menu | なし | ctx/menu key `ctxExportViewPNG` |
| PNG をクリップボードへ | export menu / 選択 ctx | なし | `copyPNG`, ctx keys `ctxCopyPNG`, `ctxCopySelPNG` (ADR-0050)。通常対象は現在ページの可視図形 |
| SVG | export menu / 選択 ctx | `⌘⇧E` | `exportSVG`, `buildSVG`, keys `ctxExportSVG`, `ctxExportSelSVG`。通常対象は現在ページの可視図形 |
| PDF | export menu / ctx | `⌘P` | `exportPDF`, `ctxExportPDF`。`_shV()` を PNG rasterize し、別 window の `window.print()` 経由 |
| `.board` | export menu | `⌘⇧S` | `exportBoard`, `ctxExportBoard`。Board 独自 JSON。`_sh()` なので全ページ・非表示図形を含む完全バックアップ |
| board JSON コピー | export menu | なし | `copyBoardJSON`, ctx key `ctxCopyBoard` |
| `.excalidraw` | export menu / ctx | なし | `exportExc` / `excScene`, `ctxExportExc`。`_shV()` なので現在ページの可視図形のみ |
| `.drawio` | export menu / ctx | なし | `exportDrawio`, `boardToDrawio`, `ctxExportDrawio`。非圧縮 mxfile。Board pages を `<diagram>` へ写すが hidden shape は除外 |
| 選択だけ PNG/SVG/.board/.drawio | 選択図形右クリック→ctx | なし | `exportSelection`, keys `ctxExportSelPNG`, `ctxCopySelPNG`, `ctxExportSelSVG`, `ctxCopySelSVG`, `ctxExportSelBoard`, `ctxExportSelDrawio`。copy 系は `copyPNG` / `copySVG` |
| PNG/SVG へのシーン埋込 | Board から PNG/SVG export 時に自動 | なし | ADR-0786。bbox 基底 PNG/clipboard PNG と SVG は scene を埋込む。viewport PNG (`exportViewportPNG`) は埋込まない |

### 10.2 インポート

`#fileImport` の accept 実測値: `.board,.svg,image/svg+xml,.png,image/png,.excalidraw,.drawio,.dio` (画像系も含む)。ドラッグ&ドロップと貼付でも同じ取込系へ入る。

| 機能 | UI での到達方法 | 識別子・実測挙動 |
|---|---|---|
| `.board` ファイル読込 | export menu「読み込み」/ `.board` file drop | `importBoard`。現在ボード全体を置換。置換前 backup を保存し、undo でも戻せる |
| `.board` JSON 貼付 | board JSON text を paste / text drop | `importBoardText`。置換ではなく `_placeCopies` で id/group/binding を remap し、landing point 中心へ複製挿入 |
| `.excalidraw` 読込 | 同上 | `importExcText`。現在ボードへ図形を挿入。未知要素・削除済み要素は読み飛ばし |
| `.drawio` / `.dio` 読込 | 同上 | `importDrawioText`。`DecompressionStream` がある環境では圧縮形式にも対応。複数ページは Board pages へ |
| SVG 読込 | 同上 / SVG XML paste | `importSvgText` / sanitizer。rect/circle/ellipse/line/polyline/polygon/path/text/image を近似変換 |
| Board 埋込 PNG/SVG 復元 | 画像 drop / picker / paste | ADR-0786。埋込 scene があれば画像ではなくボードとして復元。壊れた埋込は理由を通知して失敗 |
| 通常画像挿入 | image file drop/picker/paste | `_imgImportFile`。画像 shape 追加 |
| プレーンテキスト貼付 | `⌘V` | `_textCascade` でテキスト shape 化。`textPasted` |
| TSV 貼付 | `⌘V` | 付箋グリッド化 |
| 通常 copy の OS clipboard bridge | `⌘C` / `⌘X` | `_osCopy`, `_cpNow`。内部 clipboard に加え、OS clipboard の `text/plain` に board JSON を書く |
| Excalidraw clipboard paste | `⌘V` | clipboard JSON 検出で excalidraw import へ |
| 上限/拒否 | 大きいファイル・壊れた payload | `_bigFile` (import file 32 MiB 超拒否)、image dataURL 16 MiB 超拒否、`SHARE_MAX_SHAPES`, `imgBig`, `invalidBoard` |

---

## 11. 保存・復元・初期状態

| 機能 | UI での到達方法 | 識別子・実測挙動 |
|---|---|---|
| 自動保存 | 編集すると自動 | `Persist`, IndexedDB `board` v2, stores `docs` / `imgs`。500ms debounce |
| 耐久保存要求 | content がある状態で保存時に自動 | `Persist.requestDurable`, `navigator.storage.persist()`。ブラウザの eviction 抑制要求 |
| hidden で flush | tab/window が hidden へ遷移 | `Persist.flushIfHidden`。dirty なら即時 save |
| リロード復元 | 再オープン時自動 | IndexedDB record key `main`。shape list / viewport / docName / page metadata / causal marker を復元 |
| 画像 blob 保存 | 画像追加時自動 | `imgs` object store, content hash / `_imgKey` / img reference (ADR-0031/0035) |
| 上書き前バックアップ | 全消去/置換 import 直前に自動 | `Persist.saveBackup`, `Persist.checkBackup`, `Persist.restoreBackup`, record key は `DOC_KEY+':prev'` (ADR-0004) |
| バックアップ復元 | 次回起動時に確認ダイアログ | `backupAvailable`, `backupRestored`。一度だけ復元確認 |
| 初回サンプルボード | 保存データが一切無い初回のみ自動 | `_seedSample` (ADR-0785)。通常 shape として編集・削除・undo 可能 |
| ドキュメント名変更 | トップバー文書名 input | `#docName`, `docNameLabel`。80 字 clamp は wire/保存側の `_s80` 系 |
| 保存状態表示 | 下部ステータスバー | `#sSaved`, `saved`, `savedNow`, `savedAgo` |
| 保存容量警告 | quota が逼迫した時 toast | `quotaWarn`, `quotaExceeded` |

---

## 12. 共有・共同編集

| 機能 | UI での到達方法 | ショートカット | 識別子・実測挙動 |
|---|---|---|---|
| 共有モーダルを開く | トップバー「共有」 | なし | `#btnShare`, `UI.openShare`, `#share` |
| URL 共有 | modal 内 URL copy | なし | `#shareUrl`, `#shareCopyBtn`, hash `#b=`。圧縮 payload を URL fragment に埋込 |
| 暗号化リンク | modal の checkbox | なし | `#shareEnc`, AES-256-GCM, hash `#b=e:` / key fragment (ADR-0015)。secure context と WebCrypto が必要 |
| 平文リンク opt-out | checkbox off | なし | plaintext `z:` / `j:` 経路。`shareUrlWarn` |
| 招待リンク | direct peer 欄で invite 作成→copy | なし | `shareCreate`, `shareCopyInviteLink`, hash `#s=` (ADR-0045) |
| 手動シグナリング P2P | share modal を展開して offer/answer を貼付 | なし | `rtcCreateOffer`, `rtcOfferCopyBtn`, `rtcInviteLinkBtn`, `rtcOffer`, `rtcAnswerIn`, `rtcConnect`, `rtcOfferIn`, `rtcCreateAnswer`, `rtcAnswerCopyBtn`, `rtcAnswer`, `Net`, WebRTC DataChannel。offer/answer を利用者が別経路で受け渡し |
| 同一ブラウザ内同期 | 同一 origin で複数 tab を開く | なし | `BroadcastChannel`, `Net` |
| op 同期 | 編集すると自動 | なし | Store op-log, `validRemotePayload`, `REMOTE_OPS`, clock / `_wc` / LWW |
| ピアカーソル | 接続中 peer が動くと表示 | なし | cursor presence, ADR-0010 |
| ピア選択ハイライト | 接続中 peer が選択すると表示 | なし | selection presence, ADR-0011 |
| ピア一覧/人数 | トップバー付近/ステータス | なし | `#peerStack`, `activePeers`, `peers`, `you`, `peerJoined`, `peerLeft`, `UI.refreshPeers` |
| 接続状態 | 下部ステータスバー | なし | `#sConn`, `#sDot`, `connected`, `disconnected`, `connectFailed` |
| 全ボード置換の受信 | peer 側 import/replace 等 | なし | op `replace` / snapshot merge, `peerReplaced`。受信側は再起動時復元可能性を案内 |

---

## 13. PWA・オフライン・Electron

| 機能 | UI での到達方法 | 識別子・実測挙動 |
|---|---|---|
| PWA install | install 対応ブラウザでトップバー install icon | `#btnInstall`, inline manifest。beforeinstallprompt 系 |
| オフライン動作 | 初回ロード後ネットワーク断 | inline Service Worker。cache名 `board-v${V}`。navigate は network-first、fallback cache、非 navigate は cache-first |
| 完全単一ファイル | 常時 | 外部 script/link なし。font も外部無し。`test.mjs` が不変条件化 |
| Electron 起動 | desktop app / `npm run start` 系 | `electron/main.js`, BrowserWindow 1280x800, `loadFile('index.html')` |
| Electron 外部リンク | アプリ内 http(s) を開く操作 | `shell.openExternal` へ転送。それ以外 `window.open` は拒否 |
| Electron ナビゲーション制限 | URL 遷移/redirect/webview 試行 | `will-navigate` / redirect / `webview` attach を deny。`contextIsolation` / `sandbox` 有効 |
| Electron 単一インスタンス | 2 重起動 | `app.requestSingleInstanceLock()`。2 つ目は quit、既存 window を focus |

---

## 14. アクセシビリティ

| 機能 | UI での到達方法 | 識別子 |
|---|---|---|
| キーボード操作 | canvas focus 後の tool/create/edit shortcuts | `role="application"` canvas, `canvasHint`, `KEYMAP` |
| ツールバー ARIA | 各ボタン hover/focus | `aria-label`, `title`, `data-tool`, `aria-pressed` |
| モーダル focus trap | help/share を開いて Tab | `_focusables`, `_trapStep`, `_openDialog` |
| live announcement | 選択/ツール/ロック/回転等の操作 | `#sr`, `_ann`, ADR-0037 |
| DOM mirror | SR/支援技術から DOM 上の図形一覧 | `#shapeMirror`, `#shapeMirrorList`, `mirrorLabel`, `mirrorMore`, `tagHidden`, `tagGroup`, `srBound` (ADR-0041) |
| フォーカスリング contrast | キーボード focus | CSS focus ring。a11y audit で light/dark 両対応 |
| reduced motion | OS 設定 | `prefers-reduced-motion` |
| forced colors / high contrast | OS 設定 | `forced-colors`, `prefers-contrast:more` |
| safe-area | notch 端末 | `viewport-fit=cover`, `env(safe-area-inset-*)` |
| 既知の構造的制約 | canvas 上の意味内容 | README も明記: canvas bitmap のため全内容が SR に読めるわけではない。DOM mirror は補助だが完全代替ではない |

---

## 15. キーボードショートカット一覧

`input` / `textarea` 内では原則グローバルショートカットは発火しない。help/share modal 表示中は modal 内 focus が優先される。プレゼン中は編集ショートカットが抑止される。

| キー | 動作 | コード識別子 |
|---|---|---|
| `V` / `H` / `P` / `K` / `R` / `O` / `D` / `A` / `L` / `T` / `N` / `F` / `E` / `I` | select / hand / pen / marker / rect / ellipse / diamond / arrow / line / text / sticky / frame / eraser / eyedropper | `KEYMAP`, `pickTool` |
| Space hold | 一時 hand、離すと元ツール | `window._prevTool` |
| `Enter` | 中央に作成 / 選択図形を編集 | `createShapeKbd`, `_openLabelEditorFor` |
| `Tab` / `⇧Tab` | 図形を順/逆順巡回 | keyboard cycle |
| `Esc` | modal/menu close、gesture cancel、選択解除 | `_cancelPointerGesture`, `_scl` |
| `?` または `⇧/` | help modal | `UI.toggleHelp` |
| `⌘Z` / `⌘⇧Z` / `⌘Y` | undo / redo / redo | Store op-log |
| `⌘A` | 全選択 | select-all handler |
| `⌘C` / `⌘V` / `⌘X` / `⌘D` | copy / paste / cut / duplicate | `doCopy`, `doPaste`, cut は keydown で `doCopy();doDelete()`, `doDuplicate` |
| `⌘⇧V` | 同じ位置に貼付 | paste-in-place handler |
| `Delete` / `Backspace` | 削除 | `doDelete` |
| `⌘G` / `⌘⇧G` | group / ungroup | `doGroup`, `doUngroup` |
| `⌘⌥G` | フレームで包む | `wrapInFrame` |
| `⌘⇧L` | lock/unlock toggle | `doLock` |
| `⌘⇧H` | 非表示 | `hideSelection` |
| `⌘⇧I` | 選択反転 | `selectInverse` |
| `]` / `[` | 前面へ / 背面へ | `doBringForward`, `doSendBackward` |
| `⇧]` / `⇧[` | 最前面へ / 最背面へ | `doBringFront`, `doSendBack` |
| `,` / `.` | -15° / +15° 回転 | `doRotate` |
| `⇧R` | 90° 回転 | `doRotate(90)` |
| `⇧H` / `⇧V` | 左右 / 上下反転 | `doFlip` |
| `⇧X` | 塗り↔線交換 | `swapFillStroke` |
| `0`-`9` | 選択図形の不透明度 100%-10% | digit opacity handler |
| `⌥C` / `⌥V` | style copy / paste | style clipboard |
| `⌥B` | 選択ペン stroke を整形 | `doBeautify` |
| `⌘B` / `⌘I` / `⌘U` / `⌘⇧X` | 編集中テキストの bold / italic / underline / strike | text editor handler |
| `⌘⇧,` / `⌘⇧.` | フォントサイズ down/up | font-size handler |
| 矢印キー | 1px 移動、Shift で 10px | `nudgeSelection` |
| `⌥↑↓←→` | resize、Shift で x10 | keyboard resize |
| `⌘+` / `⌘-` / `⌘0` | zoom in / out / 100% | `zoomBy`, `zoomReset` |
| `⇧1` / `⇧2` | fit / zoom to selection | `fitToContent`, `zoomToSelection` |
| `G` / `⇧G` | grid / snap toggle | `toggleGridView`, `toggleSnapMode` |
| `M` | minimap toggle | `UI.toggleMinimap` |
| `⌘F` | 検索 box toggle | `toggleSq` |
| 検索中 `Enter` / `⇧Enter` / `⌘Enter` | next / prev / all matches | `#sqinput` handler |
| `PgUp` / `PgDn` | 前/次ページ | page nav handler |
| `⌘E` / `⌘⇧E` / `⌘P` / `⌘⇧S` | PNG / SVG / PDF / `.board` | export handlers |
| `⇧P` / `⌘Enter` | presentation start | `Presentation.enter` |

---

## 16. コンテキストメニュー地図

`#ctx` は状況依存。項目は DOM id を持たず、以下の i18n key と関数へ辿る。menu 内のキー操作は `_ctxMenuKeyNav`: ArrowUp/ArrowDown/Home/End で項目移動、Enter/Space は native activation、Esc/Tab で close。

| 状況 | 主な項目 (i18n key) | 対応処理 |
|---|---|---|
| clipboard/基本 | `ctxCopy`, `ctxPasteInPlace`, `ctxPasteAt`, `ctxPaste`, `ctxDuplicate`, `ctxDelete` | clipboard/paste/delete handlers |
| style | `ctxCopyStyle`, `ctxPasteStyle`, `ctxFillStyle`, `ctxRrect`, `ctxCorner`, `ctxShadow`, `ctxOpacity` | style op / `applyStyleToSelection` |
| connector | `ctxElbow`, `ctxCurve`, `ctxHop`, `ctxRouteReset`, `ctxReverse`, `ctxArrowHead`, `ctxStartHead`, `ctxBothEnds`, `ctxToArrow`, `ctxToLine`, `ctxUnbind`, `ctxPinAnchor` | connector route/head/binding handlers |
| text/sticky/frame | `ctxFitText`, `ctxSelContents`, `ctxFrameFit`, `ctxStickyColor`, `ctxToText`, `ctxToSticky`, `ctxTextAlign`, `ctxVAlign`, `ctxLineH`, `ctxSpacing`, `ctxWrap`, `ctxFont` | text/sticky/frame property handlers |
| link | `ctxSetLink`, `ctxOpenLink`, `ctxCopyLink` | `setSelLink`, `openSelLink`, clipboard |
| selection | `ctxSelectSameType`, `ctxSelectSame`, `ctxSelectInverse`, `ctxSelectAll`, `ctxConnect` | `selectSameType`, `selectSamePaint`, `selectInverse`, `connectSelection` |
| group/frame | `ctxWrapFrame`, `ctxGroup`, `ctxUngroup` | `wrapInFrame`, `doGroup`, `doUngroup` |
| z/transform | `ctxBringFront`, `ctxBringForward`, `ctxSendBackward`, `ctxSendBack`, `ctxFlipH`, `ctxFlipV`, `ctxRotate90` | z-order helpers, `doFlip`, `doRotate` |
| visibility/lock | `ctxHide`, `ctxShowAll`, `ctxLock`, `ctxUnlock`, `ctxUnlockAll` | `hideSelection`, `showAllShapes`, `doLock`, `unlockAll` |
| arrange | `ctxAlignLeft`, `ctxAlignCX`, `ctxAlignRight`, `ctxAlignTop`, `ctxAlignCY`, `ctxAlignBottom`, `ctxMatchW`, `ctxMatchH`, `ctxMatchWH`, `ctxSnapGrid`, `ctxSwap`, `ctxTidy`, `ctxHSpace`, `ctxVSpace` | `doAlign` / arrange helpers |
| selection export | `ctxExportSelPNG`, `ctxCopySelPNG`, `ctxExportSelSVG`, `ctxCopySelSVG`, `ctxExportSelBoard`, `ctxExportSelDrawio`, `ctxReplaceImg` | selection export/replace-image handlers |
| global view | `ctxSearch`, `ctxFit`, `ctxZoomReset`, `ctxGrid`, `ctxSnap`, `ctxMinimap` | `toggleSq`, `fitToContent`, `zoomReset`, toggles |
| board-wide edit | `ctxClear` | `doClearAll` |

---

## 17. 主要保存キー・形式

| 種別 | key / format | 使途 |
|---|---|---|
| localStorage | `board.peer` | peer id 永続化 (`PEER_ID`) |
| localStorage | `board.minimap` | minimap 表示状態 |
| localStorage | `board.theme` | theme 手動選択 (`light`/`dark`。auto は key 削除) |
| localStorage | `board.lang` | 言語手動選択 (`ja/en` 系) |
| IndexedDB | database `board` v2, stores `docs`, `imgs` | 自動保存・画像 blob |
| IndexedDB key | `main` | 現在ドキュメント |
| IndexedDB key | `DOC_KEY+':prev'` (`main:prev`) | 自己上書き保護バックアップ |
| URL hash | `#b=...` | 共有ボード payload。encrypted 時は `e:` 系 + key fragment |
| URL hash | `#s=...` | direct peer invite payload |
| file | `.board` | Board 独自 JSON。完全バックアップ |
| file | `.excalidraw` | Excalidraw 標準 JSON への変換 export/import |
| file | `.drawio` / `.dio` | draw.io mxfile への変換 export/import |
| image | PNG tEXt / SVG `<metadata>` | Board scene 埋込 (ADR-0786) |

---

## 18. 未調査・実機確認が必要な領域

以下はコード上の存在と入口は確認したが、今回は実ブラウザ/実デバイスで端から端まで操作検証していない。バグ報告再現時は個別に実測が必要。

- タッチ専用操作の細部: long-press ctx (ADR-0006)、pinch zoom preview (ADR-0030)、二本指による gesture abort、タッチ寸法/ヒット領域
- `getPredictedEvents` を使う予測インク (ADR-0023) のブラウザ差・筆圧/ポインタ種別差
- SVG import の複雑な path/transform/style/image の近似品質。基本要素変換と sanitizer の存在は確認済みだが、網羅的な視覚検証は未実施
- draw.io import/export の図形・スタイル対応表の全組合せ。compressed/uncompressed と multi-page の主経路は確認済み
- Excalidraw import/export の全 element type 対応。主要 mapping と tombstone/未知要素 skip は確認済み
- Electron packaged app 自体の起動・配布インストーラ挙動。`electron/main.js` の policy は静的確認のみ
- PWA install prompt の実ブラウザ表示条件。`beforeinstallprompt`/manifest/SW 配線の存在確認のみ
- DOM mirror のスクリーンリーダー実読み。DOM 生成と cap (`MIRROR_MAX`) は確認済み
- WebRTC direct peer の NAT 越境成功率。manual signaling / DataChannel / STUN 設定は確認済みだが実ネットワーク検証はしていない
- performance internals (spatial index, damage rect, bitmap cache, draw batching) の効果測定。これらは利用者機能ではなく内部最適化として未計測

---

## 19. 看板との差

README/紹介文と実態の間に見つかった差を事実だけ記録する。README は変更していない。

1. **ファイルサイズ表記が古い/混在している**
   - README の比較表は「単一HTML 539KB (gzip 178KB)」、直下の注記は「非圧縮は 523KB だが brotli 実転送は 146KB」。
   - 実測 (`npm test` 出力): `index.html: 565452 raw, 192825 gzip, 157111 brotli`。
   - gzip badge 178KB は test の ±10% 許容内だが、raw/brotli の文章値は現行測定と一致しない。
2. **README の機能一覧見出しが `(v1.6)` のまま**
   - 現行 `index.html` の `V` / package version は `1.7.810`。
   - その後に追加された diamond/marker/複数ページ/drawio/Excalidraw/scene 埋込等は README 内で断片的には説明されるが、先頭の機能一覧は v1.6 時点の構成に見える。
3. **マルチページについて README 内の記述が一貫していない**
   - README roadmap は「マルチページ/複数ボード・identity前提のコラボは対象外」と記述する。
   - 一方、データ持ち出し節は `.board` / `.drawio` の「全ページ」、draw.io 複数ページ取込を記述し、実装にも `pageAdd` / `pageDel` / `pageName` / `#pgBar` がある。
   - さらに実装上、無ページの新規ボードでは `#pgBar` が hidden で、visible な「最初のページを作る」入口は見つからなかった。`_pgAdd` 自体は un-paged board で Page 1 + Page 2 を作る実装になっている。
4. **「第三者サーバへの通信はゼロ」表現と WebRTC STUN の関係**
   - README は「第三者のサーバーへデータを送る通信自体がなく」と記述する。
   - 実装上、experimental direct peer connection では WebRTC ICE 用に Google STUN (`stun:stun.l.google.com:19302`, `stun:stun1.l.google.com:19302`) が設定されている。STUN はボード内容の保存/中継サーバではないが、P2P 機能使用時には第三者サーバへのネットワーク問合せが発生し得る。
5. **画像インポート上限が README と実装で違う**
   - README 機能一覧は「画像インポート … 4MB まで」。
   - 実装の `_imgImportFile` は FileReader 後の dataURL 文字列長が `16*1024*1024` を超えた場合に拒否する。structured file importer の `_bigFile` は 32 MiB だが、通常画像経路の上限はこちらである。
6. **冒頭の「形式は Excalidraw や draw.io でも開けます」と `.board` の対応表が厳密には違う**
   - 冒頭の紹介文は「形式は Excalidraw や draw.io でも開けます」と書く。
   - 互換性表では `.board` の「開ける場所」は Board のみで、Excalidraw/draw.io で開けるのは変換 export された `.excalidraw` / `.drawio` と説明されている。
7. **README の op-log 簡易例は現行 wire contract の全形ではない**
   - README architecture 節は簡易的な op 例 (`move` が dx/dy、`zorder` snapshot 形など) を示す。
   - 現行実装/CHANGELOG では move の absolute-after、zorder changes-only、page op、beautify/clear wire op、per-property LWW causal metadata 等へ更新されている。README は概念説明であって完全な wire schema ではない。

---

## 20. 再現時の最短索引

バグ報告から辿るときは、まず次の識別子で検索すると早い。

- UI 全体: `wire()`, `UI`, `#ctx`, `#stylePanel`, `#help`, `#share`
- 入力: `_on(window,'keydown')`, `ptr`, `beginPen`, `beginRectLike`, `applyResize`, `moveDelta`
- op/undo/sync: `Store`, `_cmt`, `_cOp`, `_apply`, `validRemotePayload`, `Net`
- export/import: `exportPNG`, `buildSVG`, `exportPDF`, `exportBoard`, `boardToDrawio`, `importDrawioText`, `importExcText`, `importSvgText`
- persistence: `Persist.save`, `Persist.load`, `Persist.saveBackup`, `Persist.restoreBackup`
- pages: `_pgOn`, `_pgOk`, `switchPage`, `pageAdd`, `pageDel`, `pageName`
- collaboration: `#share`, `BroadcastChannel`, WebRTC `rtc*`, presence/cursor
- a11y: `#sr`, `#shapeMirror`, `_focusables`, `_trapStep`
