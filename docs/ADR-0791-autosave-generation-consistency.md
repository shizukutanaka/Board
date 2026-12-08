# ADR-0791: autosave generation consistency — 混在世代を書かず、tomb 付きレコードを読み捨てない

- Status: accepted (implemented)
- Date: 2026-12-08
- 関連: ADR-0031 (image blob separation), ADR-0460 (wclock 永続化), ADR-0734 (delete tombstones), ADR-0790 (snapshot existence clocks)

## 背景

`Persist.save()` は画像 blob の `getAll/getAllKeys` を await した後に shape 列を
`_imgSlim()` へ通し、その後さらに `DOC_KEY+':prev'` を await してから doc を
`put()` していた。IndexedDB の request 完了は別タスクなので、この `:prev` 読み取り
待ちの間にユーザーが図形を削除できる。

削除がそこへ挟まると、shape 配列は削除前のままだが、`wc:_wc()` は put 時点の
新しい `_del` tombstone を持つ。つまり 1 つの永続レコードに「shape が居る」
「その shape は削除済み」という混在世代が書かれた。従来の `Persist.load()` は
shape を無条件採用したため、reload で削除済み図形が復活し得た。

## 決定

- save に必要な 3 つの read (`imgs.getAll` / `imgs.getAllKeys` /
  `docs.get(DOC_KEY+':prev')`) を最初に同期発行し、全部そろってから
  `_imgSlim()`・blob put/delete・doc put までを同じ continuation で実行する。
  ユーザー入力は request 成功イベントと promise continuation の間へ割り込めない
  ため、shape 列・viewport・pages・wclock は同じ世代として structured clone される。
  読み取り待ち中に起きた編集は抽出前なら丸ごと新しい世代として写り、put 後なら
  次の autosave に送られる。混在だけは発生しない。
- 既に旧版で書かれた混在レコードもあるため、`Persist.load()` は
  `wclock[id]` の勝っている `_del` がある shape を採用しない。`_add`、
  旧レコード互換の per-property clock fallback が tombstone より新しい場合は
  `_tombWins()` で shape 側を残す。tombstone 自体は state.wclock に読み残す。

## 代替案

- **save 開始時に全 shape を deep clone する**: 正しいが、画像 dataUrl を含む
  盤面で保存ごとのメモリ/CPU を倍にする。
- **mutation epoch で stale save を捨てる**: 混在は防げるが、連続編集中の保存を
  捨て続ける可能性があり、旧世代すら durable に残らない。
- **次の autosave が直すので無視する**: reload/タブ閉鎖が次の save に先行すると
  混在レコードがそのまま読まれる。今回 probe で再現した欠陥そのもの。

## 検証

`test.mjs` の fake IDB に request 発行 hook を足し、`:prev` read 時点で削除を
挟む 6 件の regression assert を追加した。旧順序では shape+tomb が同一レコードへ
書かれて失敗する。現在は tomb が durable に残り、shape と tomb の混在がなく、
手動注入した混在レコードを load しても shape は落ちて tombstone は残る。

最終計測は ADR-0790 と合わせて `node test.mjs` 3033 pass / 0 fail。
