# ADR-0797: バックアップ復元と変換インポートで無効図形が落ちたら警告する

- Status: accepted (implemented)
- Date: 2026-12-15
- 関連: ADR-0004 (self-overwrite protection), ADR-0042 (SVG import), ADR-0043 (.excalidraw import), ADR-0203 (.drawio import), ADR-0650 (drawio pages), ADR-0796 (.board dropped-shapes warning)

## 背景

ADR-0796 は `.board` 系3経路 (貼り付け / ファイル読み込み / 共有リンク) で、
`validShape` を通らない図形が一部落ちたときに成功通知を警告へ差し替えた。
同じ境界漏れが残り2面にあった。

1. `Persist.restoreBackup` はバックアップスロットの `shapes` を
   `filter(validShape)` してから復元していた。混在バックアップでは有効な
   図形だけが復元される一方、通知は常に ok の `backupRestored` だった。
2. SVG / Excalidraw / drawio の変換系インポータは、変換後の Board 図形候補
   を `filter(validShape)` に通していた。非有限数などで候補が検証に落ちても、
   生き残りが1件あれば ok の `svgImported` / `excImported` / `dioImported`
   だけが出た。drawio 複数ページ経路も同じだった。

修正前の negative-first 実行では、有効1件 + 無効1件のバックアップ復元が
`true`・有効1件の復元・ok 通知になり、無効1件の脱落は通知されなかった
(1073 pass / 1 fail)。同じ混合入力で SVG / Excalidraw / drawio も有効な
生き残りだけを取り込み、ok 通知を返すことを行動テストで固定した。

## 決定

- 受理条件・バックアップ形式・変換仕様は変えない。変えるのは通知だけ。
- `restoreBackup` は画像参照を再装着した後の配列について、フィルタ前件数
  と `validShape` 通過件数の差を脱落数として数える。脱落が1件以上なら
  成功トースト `backupRestored` を警告 `importDropped` へ差し替える。
- 変換系では「Board 図形候補へ写像された後に `validShape` で落ちた件数」
  を脱落と定義する。3つの converter は共通ヘルパー `_validDrop` を返り
  値に使い、フィルタ済み配列へ transient な `_d` 件数を載せる。
- `importSvgText` / `importExcText` / `importDrawioText` は `_d` が1件以上
  なら成功トーストを警告 `importDropped` へ差し替える。drawio の複数
  ページ経路はページごとの `_d` を集約する。
- 複数ページ drawio で1ページだけ XML/構造が壊れ、`drawioToShapes` が
  null を返した場合は、そのページを脱落として数える。圧縮 drawio で
  一部ページだけ inflate に失敗した場合も、失敗ページ数を内部引数で
  展開後の再帰呼び出しへ引き渡し、同じ警告に合算する。非圧縮・圧縮の
  どちらでも、生き残りページの取り込みは止めない。
- 取り込み・復元自体は止めない。有効な図形は従来どおり生かす。全件無効
  で生き残りが無い場合の拒否 (`invalidBoard` / restore false) も従来どおり。
- 文言は ADR-0796 と同じ静的な `importDropped` を再利用する。件数を
  埋め込まず、ja/en の重複を増やさない。

## 境界

変換系インポータはもともと損失のある写像である。未知要素・未対応要素・
Excalidraw の tombstone・空セルや空文字などの非可視内容・drawio の空
ページ省略は、ADR-0042/0043/0203/0273/0650 が定める変換セマンティクスで
あり、今回の警告対象ではない。対象は「変換器が Board 図形として作った
候補が、Board 自体の共有検証 `validShape` に不合格になった」場合と、
drawio でページそのものが parse/inflate できない場合である。この境界なら、
外部フォーマットの近似変換や非可視要素を腐敗とみなして警告を濫発しない。

TSV / 平文ペーストは外部図形を部分変換するのではなく、入力テキストから
Board が新規に付箋/text を生成する。空セルを作らないのは ADR-0273 の仕様
であり、生成図形は内部で一意 id を持つため同型の検証脱落は起きない。

## 断念した代替案

- **外部フォーマットの要素単位で脱落を数える**: 何が「要素」か (未知型、
  非可視 geometry、未対応 image 参照、path の部分点) が形式ごとに曖昧で、
  正常な lossy conversion まで警告が出る。警告の信頼性を落とすため採らない。
- **取り込みを拒否する**: 有効な生き残りまで失われる。ADR-0796 と同じく
  部分復元を優先し、通知だけを変える。
- **件数入りの新文言を足す**: 既存キーの流用で ja/en を同期済みのまま保て
  る。警告の有無が本質で、件数表示は今回の種ではない。

## 検証

- 負の確認: 新規テストだけを先に載せた未修正コードで `node test.mjs` を
  実行し、restoreBackup が `warn` ではなく `ok` を返して失敗することを
  確認した (1073 pass / 1 fail)。drawio の壊れたページと圧縮ページの
  一部 inflate 失敗についても、修正前はいずれも `ok` になり個別に
  失敗することを確認した (各 1077 pass / 1 fail)。
- 回帰テスト: restoreBackup、SVG、Excalidraw、drawio 単ページ、drawio
  複数ページ、壊れた drawio ページ、圧縮 drawio の一部 inflate 失敗で、
  混合入力が警告 `importDropped` を1回出し有効分だけを取り込むこと、
  全件有効な入力では従来の ok 通知を保つことを固定した。
  行動テスト追加は46 asserts、静的チェック追加は4件。
- 最終実行件数は REPORT.md に記録する。
