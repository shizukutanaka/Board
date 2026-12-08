# ADR-0790: snapshot existence clocks — 未保存削除と再追加を snapshot で収束させる

- Status: accepted (implemented)
- Date: 2026-12-08
- 関連: ADR-0460 (wclock 永続化), ADR-0734 (delete tombstones), ADR-0735 (snapshot tomb filter), ADR-0736/0737 (swap tombstones)

## 背景

IndexedDB への autosave は 500ms debounce されている。したがって、あるタブが
図形を削除した直後に別タブ (または同じタブの再起動) が最後の IDB レコードを
読むと、そのタブには削除前の図形が残り、削除を示す `_del` tombstone は無い。

従来の snapshot は「存在する図形」だけを運び、存在しない図形については何も
言わなかった。非空盤面同士の merge では未知 id の add だけが採用されるため、
最新側が送った snapshot で図形が省略されていても、reload 側は自分の古いコピー
を保持したままだった。逆に reload 側の stale snapshot が最新側へ届くと図形が
復活し、次の autosave で削除済みの内容が保存し直される経路があった。

ADR-0734/0735 は `_del` tombstone で stale add を落とす仕組みを入れたが、
snapshot 自体は tombstone を運ばなかった。また snapshot op の `clock` は
`ts:0` の合成時計なので、削除と再追加の新しさを比較する根拠にもならない。

## 決定

shape の存在をプロパティとは別の LWW register として扱う。

- `wclock[id]._add` は、その id を「存在する状態にした」最新の write clock。
  add / addMany / pageAdd member / del・clear・pageDel undo / replace の適用で
  記録する。`_add` が `_del` に勝つと tombstone を消す。
- snapshot の add op に乗る `wc` は従来の per-property clock に `_add` を含む。
  その `_add` だけを見て、wire validation は flat clock map として検査する
  (prototype pollution key は拒否)。
- `_snapshotMsg()` は `dlt: {id: clock}` を追加し、盤面に存在しない id の
  勝っている `_del` tombstone を live shapes とは別に運ぶ。
- snapshot 受信は live shapes の `_add` を先に採用し、その後で `dlt` を
  適用する。tombstone が勝つ場合は `Store._apply({op:'del'})` に通し、
  selection・connector unbinding・cache invalidation・damage を通常の del と
  揃える。既に図形が無い場合でも `_del` だけは保持し、次の reload に残す。
- tombstone は新しい local add/restore (`_add`) には負ける。既存の
  per-property clock は、旧版が `_add` を持たない場合の fallback としてだけ
  参照する。locked shape は通常の remote del と同じく保護する。
- 空盤面への初回 snapshot 採用でも `wc` を `_adoptWc()` へ通す。merge 経路だけ
  へ時計を限定すると、join 直後の peer は legacy fallback を持たず、後着の古い
  tombstone を弾けない。
- wclock flood cap は `_del` だけでなく `_add` も残す。プロパティ時計は後続 writeで
  self-heal するが、存在 register を落とすと re-add/tomb の順序が壊れる。
- snapshot で観測した clock は live op と同じく monotonic-clock floor を上げる。
  floor が低いままだと、受信後の local restore が古い wall-clock で tomb に負ける。

通常 live op の wire 形式は変えない。`dlt` は snapshot の付帯情報であり、
旧版の受信側が無視しても従来どおり snapshot merge は動く。

## 代替案

- **削除直前に強制 flush する**: delete 直後の reload 競合だけは減るが、
  IndexedDB write の完了を UI 操作に同期させると削除操作が遅くなる。
  また同期中の他タブが既に古いレコードを読んでいる場合は解決しない。
- **snapshot に削除済み shape のダミー body を載せる**: wire validation と
  undo payload の都合上、実在しない geometry/type を作る必要がある。
  tombstone clock だけを運ぶ方が小さく、意味も明確。
- **absence を remove-always-wins で扱う**: 実装は小さいが、削除後の undo
  restore や正当な再追加まで古い tombstone が消す。`_add` を持たないと
  順序付けできない。

## 検証

`test.mjs` に wave5-board27 として 19 件追加 (残り 6 件は ADR-0791 の autosave race):

- 削除側 snapshot が `dlt.rwDel27` tombstone を運び、観測側の monotonic-clock
  floor を上げる。
- reload 直後の stale copy が tombstone merge で消え、receiver 側にも tombstone
  が残り、双方向 snapshot 後に id 集合が一致する。
- tombstone より新しい add は local で勝ち、snapshot 経由で削除側を治す。
- 古い tombstone は新しい re-add を消さず、勝った側の `_add` が残る。
- 空盤面採用でも per-property clock が残り、古い tombstone を弾き、新しい
  tombstone には従う。
- wclock flood cap が `_add` を残し、cap 後も古い snapshot tombstone を弾く。
- flat `wc` の prototype pollution key は validRemotePayload で拒否する。
- `wc:null` / `dlt:null` は crash せず無視し、`dlt.__proto__` は wclock を
  prototype pollution できない。

`node test.mjs` は ADR-0791 を含め 3033 pass / 0 fail。raw size は
568,310 → 573,149 bytes、gzip は 194,080 → 195,680 bytes。実装が約 4.8KB
増えたため、暴走ガードの `RAW_CEILING` は ADR-0786 の前例に倣い
555KiB → 560KiB とした (ハードなサイズ予算ではない)。
