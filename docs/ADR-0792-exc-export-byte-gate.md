# ADR-0792: exc export byte gate — バイト未着の画像で書き出し全体を止めない

- Status: accepted (implemented)
- Date: 2026-12-10
- 関連: ADR-0035 (img ref hygiene), ADR-0098 (.excalidraw export), ADR-0231 (exc image files), ADR-0353 (image caption), ADR-0594 (exc export visible only)

## 背景

受信した画像は、バイトチャンクが届くまでの間 `img` ref だけを持ち `dataUrl`
を持たない形で盤面に存在する (ADR-0035。ピアが途中で離脱すればその状態が
残り続ける)。この形は `validShape` を通る正当な状態だが、`excScene` の
image ケースは無条件に `s.dataUrl.match(...)` を呼んでいたため、未着画像が
1 つあるだけで `.excalidraw` 書き出し全体が TypeError で死んでいた。
`exportExc` 側に try/catch は無く、クリックしてもファイルもトーストも
出ない — 壊れた 1 値が全体を黙って止める形だった。

他の書き出し経路は同状態を処理できていた: buildSVG は `data:image/` で
始まる文字列のときだけ `<image>` を出し、drawio は `dataUrl` が無ければ
`shape=image;` を付けず通常セルとして出す。落ちるのは exc だけだった。

また `dataUrl` が文字列でも `data:` で始まらない値は、現行コードでは
files に載って書き出されるが、再取り込み側 (excToShapes) は
`/^data:image\//` を満たさない files を捨てるため、往復で画像が黙って
消えていた (書き出し側と取り込み側の非対称)。

## 決定

- `excScene` の image ケースに、buildSVG・再取り込みと同基準の門
  (`_iS(dataUrl) && /^data:image\//`) を置く。バイトが載らない画像は
  要素も files エントリも出さない。
- ラベル付き画像が門で落ちる場合、ラベルテキストだけは独立した
  container text として出す (buildSVG が画像なしでもラベルを出す流儀)。
  再取り込みでは親が居ないため独立テキストとして残り、情報は落ちない。

## 代替案

- **fileId だけあって中身のない files エントリを出す**: 再取り込みで
  黙って捨てられる点は変わらず、Excalidraw 本体でも壊れた画像になる。
- **書き出し全体をエラーにして止める**: 未着 1 件のために盤面全体の
  書き出しを諦めるのは過剰。SVG/drawio が「出せるものだけ出す」で
  揃っている以上、exc も同じにすべき。
- **到着を待ってから書き出す**: exportExc は同期経路で、到着はピア都合。
  UI を非同期化する変更はこの欠陥への対処として大きすぎる。

## 検証

`test.mjs` に回帰テストを追加: 未着画像 (ref のみ)・ラベル付き未着画像・
`data:` でない dataUrl の画像を含む盤面で `excScene` が投げず、画像要素と
files エントリが出ず、他の図形は通常どおり出て、ラベルは独立テキスト
として往復後も残ることを固定した。修正前は同じ入力で TypeError になった
(プローブで実測)。

なお `.board` / 共有リンクの書き出し (sceneJSON) は落ちないが、未着画像は
`img` ref が落ち dataUrl も無い形で書き出され、読み戻してもバイトは
二度と届かない (ref は送信側ピアのストアのキーで、ファイル単体では
解決できない)。これは「まだ手元に無いバイトは書き出せない」という
本質的制限であり、本 ADR の対象外として記録に留める。
