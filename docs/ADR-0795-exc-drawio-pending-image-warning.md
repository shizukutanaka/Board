# ADR-0795: .excalidraw / .drawio 書き出しでも未着画像を警告する

- Status: accepted (implemented)
- Date: 2026-12-10
- 関連: ADR-0792 (exc export byte gate), ADR-0793 (export pending-image warning), ADR-0794 (embed/clipboard pending-image warnings)

## 背景

ADR-0793 は `.board` 書き出しと共有リンクで、ADR-0794 は PNG/SVG 埋め込み
シーンとクリップボード経由で、受信途中の画像 (バイト未着、`img` ref のみ)
が復元不能な形で境界を越える場合に警告を出すようにした。

残っていた書き出し面を全数列挙して実測したところ、`.excalidraw` /
`.drawio` の2面が同じ欠陥パターン (受理された状態が書き出し境界で黙って
喪失し、送信側に何も伝わらない) を持っていた:

- `exportExc` は `_oT('exportedExc')` を無条件に出す。`excScene` は
  ADR-0792 の `data:image/` 門で未着画像の要素自体を落とすため、画像は
  黙って消え、ラベルだけが独立テキストとして残る。
- `exportDrawio` は `_oT('dioExported')` を無条件に出す。`_dioCells` の
  画像セルは `_du(s)` が無いと `shape=image` も `image=` も付かず、未着
  画像は黙って空の矩形セルとして書き出される (実測で確認)。
- 両関数とも `_pendImgN` を参照していなかった。選択書き出し
  (`exportSelection('drawio')`) も同じ `exportDrawio` を通る。

## 決定

- 判定は ADR-0793/0794 と同じ `_pendImgN` に一本化する。
- `exportExc`: 書き出し対象は `_shV()` (現在ページの可視図形、ADR-0658)
  なので `_pendImgN(_shV())` で判定し、未着画像がある場合は成功トーストの
  代わりに警告トースト `exportImgPending` を出す。無い場合は従来どおり
  `exportedExc`。
- `exportDrawio(shapes)`: 引数の shapes に対して `_pendImgN(shapes)` で
  判定し、同様に `exportImgPending` / `dioExported` を切り替える。
- 文言は既存キー `exportImgPending` を再利用する (新規 i18n キーは作ら
  ない)。「保存しましたが、受信途中の画像は開いても表示されません」は両
  形式にそのまま適合する。
- 書き出し内容そのもの (excScene / _dioCells の変換結果) と書き出し自体は
  変えない。変えるのは成功時トーストの警告への差し替えだけ。

## 対象外

- `exportViewportPNG` / `exportPDF`: シーンを埋め込まず復元可能性を主張
  しない出力のため、ADR-0794 と同じ判断で対象外。
- `_osCopy` (⌘C/⌘X の OS クリップボード橋): 同一ボード内の貼り付けは内部
  クリップボード経由で無損失であり、コピー時点で貼り付け先が内部か外部か
  区別できないため、ADR-0794 と同じ判断で対象外。

これで書き出し面の全数に対して警告の流儀が通ったことになる。

## 検証

- 修正前実測: 両関数の無言喪失 (無条件の成功トースト + excScene の要素
  脱落 + _dioCells の中空矩形セル) を現行 main で確認。
- 回帰テスト: 静的チェック2件 + 行動テスト3アサートを追加し 3065 → 3070
  pass / 0 fail (減少なし)。修正前コードでは新規チェックが落ちる負の確認
  済み。
- 未着画像が無い通常ケースでは従来どおりの成功トーストになることを行動
  テストで固定。
