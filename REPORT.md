# REPORT — board-restore-import-inventory

日付: 2026-12-15
ブランチ: `lane/board-restore-import-inventory` (起点 `main 59cd0b9`)

## 結論

仮説は成立した。`Persist.restoreBackup` と SVG / Excalidraw / drawio 変換インポートには、有効な生き残りを取り込みつつ、壊れた要素の脱落を成功通知だけで閉じる経路が残っていた。さらに棚卸し中に、drawio では「図形候補が invalid」以外の部分脱落として、複数ページの一部ページだけ壊れた場合と、圧縮ページの一部だけ inflate に失敗した場合も同じ黙った脱落になることを確認した。

既存の ADR-0796 と同じ作法で是正した。取り込み・復元自体は止めず、有効な生き残りは残し、成功トーストだけを `importDropped` 警告へ差し替える。`.board` 系3経路は ADR-0796 で警告済みなので触っていない。

## 対象経路の一覧と脱落挙動の実測

「修正前実測」は、混合入力 (有効な要素 + 非有限幅などで `validShape` に落ちる要素、または壊れたページ) を与えたときの通知である。SVG / Excalidraw / drawio / restoreBackup については、起点 `59cd0b9` の `index.html` と本レーンのテストを `/tmp` の一時コピーで組み合わせ、旧挙動を期待する negative-control として実行して確認した。リポジトリ内のテスト自体は弱めていない。negative-control では behavioural suite が完走し、不足していたのは未実装を示す4つの静的チェックだけだった (`3126 pass, 4 fail`)。

| 経路 | 入口 | 修正前実測 | 修正後 |
|---|---|---|---|
| バックアップ復元 `Persist.restoreBackup` | 起動時の backup 確認ダイアログ | 有効1件 + 無効1件で有効分だけ復元しつつ `ok` / `backupRestored` | 有効分は復元し、`warn` / `importDropped` |
| SVG 変換 | SVG markup paste/drop、`image/svg+xml` clipboard item、`.svg` file picker/drop | invalid 候補を落としても `ok` / `svgImported` | 生き残りを取り込み、`warn` / `importDropped` |
| Excalidraw 変換 | JSON paste/drop、`.excalidraw` file picker/drop、内容検出された excalidraw JSON | invalid 候補を落としても `ok` / `excImported` | 生き残りを取り込み、`warn` / `importDropped` |
| drawio 単ページ変換 | mxfile paste/drop、`.drawio` / `.dio` file picker/drop | invalid 候補を落としても `ok` / `dioImported` | 生き残りを取り込み、`warn` / `importDropped` |
| drawio 複数ページ変換 | 複数 `<diagram>` を持つ mxfile | ページ内の invalid 候補脱落に加え、1ページだけ構造不正でも `ok` / `dioImported` | 図形単位の脱落とページ単位の脱落を集約し、`warn` / `importDropped` |
| 圧縮 drawio | deflate-raw+base64 `<diagram>`、複数ページ対応再帰 | 一部ページだけ inflate 失敗でも、残りが開けば `ok` / `dioImported` | 失敗ページ数を再帰呼び出しへ渡し、`warn` / `importDropped` |
| `.board` paste / file / share-link | 既存 importBoardText / importBoard / importFromHash | ADR-0796 ですでに警告済み | 変更なし |
| PNG/SVG embedded scene | Board 書き出し画像に埋め込まれた scene | `_restoreScene` から `.board` import 経路へ入るため ADR-0796 の警告を継承 | 変更なし |
| TSV / 平文 paste | `_textCascade` 末尾 | 外部図形の部分変換ではなく Board が新規に sticky/text を生成。空セル省略は ADR-0273 の仕様で、生成図形は `validShape` 落ちしない | 対象外 |
| raster image import | PNG/JPEG等の画像ファイル、clipboard image | 図形1件の生成であって要素リストの部分変換ではない。embedded Board scene を持つ PNG は上記 `.board` 経路 | 対象外 |

補足: 未知要素・未対応要素・Excalidraw tombstone・空文字/空セル・drawio 空ページの省略は、ADR-0042/0043/0203/0273/0650 が定める lossy conversion の仕様であり、今回の警告対象にしなかった。対象にしたのは (a) Board 図形候補として生成された後に共有検証 `validShape` で落ちる腐敗と、(b) drawio でページそのものが parse/inflate できない腐敗である。

## 是正内容と根拠

- `_validDrop(a)` を追加し、3つの converter (`svgToShapes` / `excToShapes` / `drawioToShapes`) が返す filtered array に transient な `_d` 脱落件数を載せるようにした。
- 成功トースト分岐 helper `_dT(dropped, successKey)` を追加し、脱落1件以上なら ADR-0796 と同じ `importDropped`、0件なら従来の成功キーを出すようにした。
- `restoreBackup` は画像参照の再装着後に `validShape` 脱落数を数え、`backupRestored` を必要時だけ警告へ差し替える。
- `importSvgText` / `importExcText` / `importDrawioText` は `_d` を見て `svgImported` / `excImported` / `dioImported` を必要時だけ警告へ差し替える。
- drawio 複数ページは各ページの `_d` を集約する。`drawioToShapes` が null になる壊れたページはページ脱落として数える。フォールバックの扁平化経路でも同じページ脱落数が残るようにした。
- 圧縮 drawio は `Promise.all` で一部だけ inflate に失敗したとき、失敗ページ数を内部引数 `pd` として再帰呼び出しへ渡す。全件失敗・非対応エンジンでは従来どおり `dioCompressed` 警告で何も取り込まない。
- 文言は新規追加せず、ja/en 両方ですでに同期済みの `importDropped` を再利用した。

根拠は ADR-0796 と同じく、「部分復元の価値を残しつつ、境界での喪失を成功として報告しない」ためである。受理条件、バックアップ形式、変換仕様、看板、版数は変更していない。

詳細は `docs/ADR-0797-restore-conversion-dropped-shapes-warning.md` に記録した。

## テスト結果

### 対象テスト

追加した対象カバレッジは **46 behavioural asserts + 4 static checks = 50件**。内訳:

- restoreBackup 混合/全件有効: 7 asserts
- Excalidraw 混合/全件有効: 7 asserts
- SVG 混合/全件有効: 7 asserts
- drawio 単ページ混合/全件有効: 7 asserts
- drawio 複数ページ混合/全件有効: 9 asserts
- drawio 複数ページの壊れたページ脱落: 5 asserts
- 圧縮 drawio の一部 inflate 失敗: 4 asserts
- 静的配線チェック: 4件

これらは `test.mjs` の monolithic behavioural suite 内に追加され、全走で実際に実行された。

### negative-first / negative-control

- 未修正コードに最初のテストだけ載せた時点: `node test.mjs` は **1073 pass / 1 fail**。混合バックアップ復元が `warn` ではなく `ok` を返して失敗した。
- drawio 壊れたページ用テストを追加し、ページ脱落修正前に実行: **1077 pass / 1 fail**。複数ページ drawio が `warn` ではなく `ok` を返して失敗した。
- 圧縮 drawio の一部 inflate 失敗について、修正前コードを `/tmp` の negative-control で実行: **1077 pass / 1 fail**。`warn` ではなく `ok` を返して失敗した。
- 起点 `59cd0b9` に対する元の conversion/restore 混合入力も `/tmp` の negative-control で旧通知 (`ok` + 各成功メッセージ) になることを確認した。 behavioural suite 完走、未実装の静的チェック4件のみ失敗 (`3126 pass / 4 fail`)。

### 最終全走

コマンド: `node test.mjs`

- **3139 pass / 0 fail**
- behavioural tests: passed
- electron external-link policy check: passed
- size 計測: `index.html` **576500 raw bytes / 196926 gzip / 160164 brotli**
- raw size guard (`563 * 1024 = 576512`) に対し **12 bytes 下**で合格

## 未検証事項

- 実ブラウザ上での手動 UI 確認はしていない。検証は Node 上の fake DOM / mini DOM / native CompressionStream/DecompressionStream によるテストである。
- 実際の大規模 drawio ファイルや draw.io アプリが出力する多様なページ属性での網羅確認はしていない。テストは代表性のある XML/deflate 入力で実施した。
- `slice(0,64)` による drawio/Board ページ上限を超えた場合の扱いは、既存のページ数上限として変更していない。今回の腐敗検出とは別の製品上限であり、警告要否は別途判断が必要である。
- Excalidraw image の files 欠落、SVG/Excalidraw/drawio の未対応要素や近似変換は、既存の lossy conversion 仕様として警告対象にしていない。

## ループへの還元

- インポータの脱落棚卸しは、外部フォーマットの要素単位ではなく「Board の共有 validity 境界」で数えると、未知要素や意図的な近似変換を腐敗と誤検出せずに済む。次に同型レーンを回すときもこの境界を先に確認するとよい。
- drawio のように「ページ」という上位コンテナがある形式では、図形単位の dropped count だけでは足りない。ページ parse/inflate 失敗は別の loss channel として数える必要がある。今後コンテナ型インポータを足す場合は最初から2層で棚卸しすること。
- monolithic test harness は最初の assertion failure で後続経路が潰れる。複数経路の negative-first を取る場合は、1件ずつ修正前失敗を確認するか、リポジトリ外 negative-control で旧挙動を個別に固定する。
- raw size guard がギリギリの単一ファイルでは、警告分岐を増やすたびに専用文言や重複分岐を足すとすぐ ceiling に当たる。`_validDrop` / `_dT` のような小さな共有部品と既存 i18n キー再利用が有効だった。

## 選ばなかった案と理由

- **外部フォーマットの要素単位で全脱落を数える案**: 未知型、非可視 geometry、未対応画像参照、path の部分点など「要素」の意味が形式ごとに曖昧で、仕様上の lossy conversion まで警告が出る。警告の信頼性が下がるため採らなかった。
- **部分脱落があれば取り込み/復元を拒否する案**: 有効な生き残りまで失われる。ADR-0796 と同じく、復元可能性を優先して通知だけを変えた。
- **件数入りの新しい警告文言を追加する案**: ja/en の重複と raw size を増やす。今回必要なのは喪失があった事実の表面化であり、既存 `importDropped` で足りる。
- **圧縮失敗ページを無視したままにする案**: ADR-0324 は圧縮・非圧縮で全ページ挙動を揃える方向だが、一部 inflate 失敗を黙認するとその約束が静かに破れる。全件失敗は既に `dioCompressed` で表面化しているため、部分失敗も同じく黙らない形にした。
- **ページ上限超過まで今回警告する案**: 64ページ上限は腐敗ではなく既存の製品/安全上限であり、今回の「壊れた要素・ページの黙った脱落」とは別問題と判断した。REPORT の未検証事項に残した。
