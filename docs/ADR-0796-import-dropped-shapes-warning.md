# ADR-0796: .board 取り込みで無効図形が落ちたら警告する

- Status: accepted (implemented)
- Date: 2026-12-13
- 関連: ADR-0793 (export pending-image warning), ADR-0794 (embed/clipboard pending-image warnings), ADR-0795 (exc/drawio pending-image warning)

## 背景

ADR-0793〜0795 は「受理された状態が境界で黙って喪失し、送信側に何も伝わ
らない」欠陥パターンを書き出し側の境界で潰した。同じパターンは取り込み
側にも残っていた。`.board` ペイロードは `validShape` を通らない図形を落
とすが、これは受理側検証として正しい。問題は、一部だけ落ちた場合でも成
功通知だけが出て、落ちた事実が利用者に伝わらないことだった。

本体プローブで現行 main `21be72e` を実測したところ、`importBoardText` に
有効2件 + 無効2件 (id 無し / 未知 type) の `.board` ペイロードを渡すと、
戻り値は `true`、取り込みは有効な2件だけ、通知は ok の「Imported 2」の
みだった。2件落ちた事実はどこにも出なかった。

脱落が起きる `.board` 系の明示的な取り込み経路は3つある:

- `importBoardText`: 貼り付け / テキストドロップ経由の追加取り込み
- `importBoard`: `.board` ファイル読み込みによるボード置換
- `Share.importFromHash`: 共有リンクによるボード置換

PNG/SVG に埋め込まれたシーンの再オープン (`_restoreScene`) は別実装ではな
く `importBoard` へ委譲しているため、この3経路の配線で警告を引き継ぐ。

## 決定

- 取り込みの受理条件は変えない。`validShape`、件数上限、全件無効時の拒否
  は現行どおりとする。変えるのは通知だけ。
- 3経路とも、入力 `shapes` 件数と `filter(validShape)` 後の件数の差を脱
  落数として数える。
- 脱落が1件以上あれば、その経路の成功通知1回を警告トースト
  `importDropped` に差し替える。取り込み自体は止めず、有効な図形は従来
  どおり取り込む。
- 脱落ゼロなら従来の成功通知をそのまま出す
  (`imported` + 件数 / `loadedBoard` + 件数 / `imported`)。
- 文言は件数を埋め込まない静的文言とし、ja/en 両方に追加する:
  - ja: `⚠ 一部の図形は壊れていたため取り込めませんでした`
  - en: `⚠ Some shapes were invalid and were not imported`

## 対象外

- Excalidraw (`importExcText` / `excToShapes`)、drawio
  (`importDrawioText`)、SVG (`importSvgText`) の変換系インポータ。未知要素
  や表現できない要素を落とすのは変換の本質であり、今回の `.board` 検証
  境界の種ではない。
- `Persist.load` などの自動復元経路。利用者の明示操作ではないため通知し
  ない。
- リモート op の検証 (`validRemotePayload`)。wire 上の不正 op 拒否は別境
  界の問題として扱う。

## 検証

- 修正前実測: 本体プローブで `importBoardText` が有効2件のみを取り込み、
  ok 通知だけを出し、無効2件の脱落を通知しないことを現行 main
  `21be72e` で確認済み。
- 負の確認: 新規テストだけを先に載せた未修正コードで `node test.mjs` を
  実行し、静的チェック4件と `.board` paste の行動テストが失敗することを
  確認した (1069 pass / 5 fail)。
- 回帰テスト: 混在ペイロードで3経路すべてが警告 `importDropped` を1回出
  し有効分を取り込むこと、全件有効な paste では従来どおり ok の
  `imported` 通知だけが出ることを固定。静的チェックで3経路の配線と
  ja/en キーを固定。最終実行は 3089 pass / 0 fail
  (現行 main の 3070 から静的4件 + 行動15件の純増)。
