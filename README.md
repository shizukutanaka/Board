# Board

**The whiteboard that is a file.** Offline-first infinite whiteboard. Zero install. Zero sign-up. Zero ads.
単一HTMLファイル。ダブルクリックで動く。アカウント不要。広告なし。

[![License: MIT](https://img.shields.io/badge/License-MIT-00C4CC.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-1.7.810-00C4CC.svg)](CHANGELOG.md)
[![Size](https://img.shields.io/badge/size-~192KB%20gzip-00C4CC.svg)](index.html)
[![Offline](https://img.shields.io/badge/offline-first-00C4CC.svg)](#offline)
[![A11y](https://img.shields.io/badge/WCAG-AAA-00C4CC.svg)](#accessibility)

![Board screenshot — the first-run sample board](docs/images/screenshot.png)

*起動直後の画面。初回はサンプルボードが開きます / First launch, showing the built-in sample board — rendered from the single `index.html`, no server, no build.*

**Built to outlive its maker.** A board is a file on your disk — not a row in someone's database. There is no server to shut down and no account to lose: if this project disappeared tomorrow, your boards still open, and the format also opens in Excalidraw and draw.io.
作り手より長く生きる設計です。ボードは誰かのデータベースの中ではなく、あなたのディスク上のファイルです。サーバーもアカウントもないので、このプロジェクトが明日消えてもボードはそのまま開け、形式は Excalidraw や draw.io でも開けます。

## 使い方 / Quick Start

### デスクトップアプリ (正規の配布形態) / Desktop app (canonical form)

Board の正規の配布形態はデスクトップアプリ(`index.html` をそのまま表示する最小の Electron 殻)です。
配布物: Windows = portable `.exe` / macOS = `.zip` / Linux = `.AppImage`。
ソースからの起動・ビルドには Node.js 24 LTS を使用してください / Use Node.js 24 LTS to run or build from source.

```bash
git clone https://github.com/shizukutanaka/Board && cd Board
npm install
npm start          # アプリとして起動
npm run dist       # dist/ に配布物をビルド
```

> **未署名です。** コード署名・公証を行っていないため、初回起動時に Windows SmartScreen
> (「WindowsによってPCが保護されました」) や macOS Gatekeeper (「開発元を検証できません」)
> の警告が出ることがあります。macOS では右クリック →「開く」で起動できます。
> `v*` タグを push すると GitHub Actions (`.github/workflows/release.yml`) が `index.html` と
> 3 OS の配布物を GitHub Releases に自動添付します。手動実行 (workflow_dispatch) では Release を作らず、
> Actions の artifact としてのみアップロードします。
>
> アプリ版はアプリ内での外部ページへの遷移と新規ウィンドウを禁止しています。図形に付けたリンク (🔗) のうち
> `http` / `https` のものは OS の既定ブラウザで開き、それ以外のスキーム (`file:` など) は開きません。

### ブラウザで使う: 1ファイルを直接ダウンロード / Download the single file

同じ `index.html` はブラウザ単体でも従来どおり動作します。

**[⬇ index.html を直接ダウンロード (最新版)](https://github.com/shizukutanaka/Board/raw/HEAD/index.html)**
&nbsp;·&nbsp;
[リポジトリ上でプレビュー / view on GitHub](https://github.com/shizukutanaka/Board/blob/HEAD/index.html)

上のリンクを右クリック →「名前を付けて保存」で `index.html` を保存し、ブラウザで開くだけ。
これ以外に必要なものは何もありません(サーバー・ビルド・登録すべて不要)。

> リンク先の GitHub ページ右上の「Download raw file」ボタンからも保存できます。
> 特定バージョンの完成品が必要な場合は `HEAD` をタグ名(例 `v1.7.68`, 公開後)に置き換えてください。

### CLI で取得する場合

```bash
# リポジトリの既定ブランチから index.html だけを取得
git clone --depth 1 https://github.com/shizukutanaka/Board && cp Board/index.html .
# または curl で1ファイルだけ
curl -L -o index.html https://github.com/shizukutanaka/Board/raw/HEAD/index.html
```

```bash
# 開く (サーバー不要)
open index.html       # macOS
xdg-open index.html   # Linux
start index.html      # Windows
```

ブラウザに `file://` でも、任意の静的ホスティング (GitHub Pages / Cloudflare Pages / S3 / Netlify) でも動作。

---

## やらないこと / What Board never does

- **広告なし / No ads** — アプリに広告は入りません。
- **追跡なし / No tracking** — 解析もトラッキングもありません。第三者のサーバーへデータを送る通信自体がなく、`node test.mjs` が「外部オリジンゼロ」を検証しています。
- **作成者はデータを持たない / The creator never receives your data** — ボードはあなたのブラウザ内（IndexedDB）にだけ保存されます。外に出るのは、あなた自身がファイルや共有リンクを書き出して渡したときだけです。

No accounts, no ads, no tracking — and no server to send anything to. Your board stays in your browser's storage, on your device; the only way it ever leaves is a file or share link you export yourself.

---

## なぜ Board か / Why Board

既存のホワイトボードはどれも何かを諦めている。

| | Miro | Excalidraw | tldraw | **Board** |
|---|---|---|---|---|
| 登録不要 | ✗ | ✓ | ✓ | **✓** |
| 単一ファイル配布 | ✗ | ✗ | ✗ | **✓** |
| E2E 暗号化 | ✗ | 部分 | ✗ | **✓ AES-256-GCM (ADR-0015)** |
| 完全オフライン | 部分 | ✓ | ✓ | **✓ PWA** |
| サイズ | 数MB | ~1MB | ~2MB | **単一HTML 563KB (gzip 192KB)** |
| 広告・トラッキング | あり | なし | なし | **ゼロ** |
| 料金 | 無料は編集可能ボード3枚まで / 有料 $8-20/人/月 | 無料 + Plus | 無料 (tldraw offline) / SDK商用有料 | **完全無料** |

Board は `index.html` 一枚。自分のドメイン、USB、社内ネット、オフライン PC — どこでも動く。

> **サイズの基準**: 他社列は非圧縮のアプリバンドル概算のため、Board も非圧縮 (563KB) を併記した。
> 実際の転送量は静的ホストが brotli を返すので **約 157KB**。
> [HTTP Archive Web Almanac 2025](https://almanac.httparchive.org/en/2025/page-weight) が報告する
> モバイルページ重量の中央値 2,362KB に対し、およそ **1/15**。
> 数値は `node test.mjs` が実測し、この README のバッジと ±10% 以内で一致することを検証している。

## 主要機能 / Feature highlights

### 描画
- ペン (手描き、筆圧・速度連動の可変線幅) / 矩形 / 楕円 / 直線 / 矢印 / テキスト / 消しゴム / 付箋 (Sticky) / フレーム (Frame)
- 無限キャンバス、パン & ズーム (0.1x–16x)、ピンチズーム
- ストローク色 7 + カスタムカラー / 塗り 7 + カスタムカラー / 太さ 1–32 / 不透明度 10–100% / 線種 (実線・破線・点線)
- ネイティブカラーピッカー (任意の 24bit 色をストローク・塗りに指定可)
- グリッド表示 + グリッドスナップ (⇧G)、サブピクセル描画
- 軸拘束 (Shift で直角・45°スナップ、正方形・正円)
- 画像インポート (ドラッグ&ドロップ / クリップボード貼付、4MB まで)

### 編集
- マーキー選択、Shift+クリックで加算選択
- ドラッグ移動、キーボード移動、8 ハンドルでリサイズ (line/arrow は端点、回転シェイプも対応)。
  リサイズ中は近傍シェイプの辺/中心へオブジェクトスナップ、角ハンドル + Shift で縦横比を保持、
  Alt で中心固定リサイズ
- グループ化 / 解除 (Ctrl+G / Ctrl+Shift+G)
- 整列 (左右上下・中央・均等配置)、z 順序操作 (前面 / 背面 / 一段前後)
- 左右反転 / 上下反転 (⇧H / ⇧V、選択 bbox 中心でミラー、可逆)
- rect / ellipse の中央ラベル (ダブルクリック、または選択して `Enter` で編集 — ADR-0013、
  フローチャート向け)
- 付箋・テキストの日本語折り返しに禁則処理 (JIS X 4051: 行頭の句読点・閉じ括弧をぶら下げ、
  行末の開き括弧を追い出し)。描画・自動高さ・SVG 出力すべてに適用
- シェイプロック (右クリック → ロック、誤操作防止。移動・リサイズ・削除・消去すべて不可、可逆)
- バインドコネクタ (矢印/直線の端点をシェイプに束縛、移動に追従 — フロー図向け)
- コネクタ(エッジ)ラベル (矢印/直線をダブルクリック → 中点にラベル、判断分岐の "yes"/"no" 等。
  canvas/SVG パリティ、`upd` op で可逆・同期対応 — ADR-0003)
- 回転 (`,`/`.` で 15° 単位 CCW/CW、または上辺の回転ノブをドラッグ [Shift で 15° スナップ]、
  矩形・楕円・付箋・テキスト・画像・フレーム、複数選択は群中心で公転、SVG/ミニマップ/コネクタ
  追従も対応、undo/redo 可逆)
- シェイプ検索 (Ctrl+F でラベル・テキスト・型名を検索、マッチをオレンジ枠ハイライト)
- スマート整列ガイド (移動時に他図形の辺・中心へスナップ、ガイド線表示 — Excalidraw 風)
- フォーマットペインター (Alt+C / Alt+V でスタイル転写)
- スケッチ整形 (Alt+B、ADR-0005): 矩形・楕円・直線に近いペン描画を選択して整形すると、
  対応する図形へ変換(依存ゼロの幾何ヒューリスティック、ML なし)。複数選択でも1回の undo
- Undo/Redo 最大 500 段 — **全 op が完全可逆** (z 順序・グループ・整列も含む)
- コピー / ペースト / 切り取り / 複製 (Ctrl+C/V/X/D)
- 削除 (Del/Backspace)、全選択 (Ctrl+A)、右クリックコンテキストメニュー
- 図形リンク (`s.link`): ctx「リンクを設定…」で https?:// URL を付与 — 🔗 バッジ表示、
  ⌘+click (Win/Linux は Ctrl+click) または ctx「リンクを開く」で別タブ表示。
  リンクのコピーも ctx から。drawio の Edit Link・excalidraw `link` と往復

### コラボレーション / Sync
- 同一ブラウザのタブ間: BroadcastChannel で即時同期
- 端末間: WebRTC DataChannel (手動シグナリング、サーバー不要)
- URL ハッシュにスナップショットを載せて共有 (`#...`)。既定で AES-256-GCM E2E 暗号化 — 鍵はリンクのフラグメント内 (ADR-0015)。平文リンクはオプトアウト可能
- CRDT clock 付き op-log、受信 op は型 allow-list で検証。画像の `dataUrl` は
  `data:image/` のインライン URL のみ許可 — 外部 URL は拒否され、悪意あるピアが
  トラッキングピクセル/IP 露出を仕込むことはできない (v1.7.69)
- ピアカーソル表示 (ADR-0010): 接続中の相手のポインタ位置をリアルタイム表示。
  非永続(undo・保存の対象外)、共同編集セッション中のみ意味を持つためプレゼン中は非表示
- ピア選択ハイライト (ADR-0011): 相手が選択中の図形に相手の色の細い破線枠を表示。
  同じ図形を同時に編集して LWW で片方が上書きされる事故を、編集前に気づける

### プレゼンテーション
- フレームを左→右順に全画面表示 (⇧P / Ctrl+Enter)、←/→/Space でナビゲート
- レーザーポインタ (発表中、ポインタ位置に赤い発光ドットを追従表示)
- ミニマップ (右下、クリックでジャンプ、`M` キーで表示切替 — 設定は次回起動後も保持)

### 永続化
- IndexedDB 自動保存 (500ms デバウンス)、リロード後も状態復元
- 初回起動サンプル (ADR-0785): 保存データが一切無い場合に限り、小さなサンプルボードを1回だけ自動配置。既存データには触れず、通常の図形として編集・削除・Undo 可能
- ドキュメント名編集可
- 自己上書き保護 (ADR-0004): 全消去・インポートで置き換えられる直前のボードを自動バックアップ。
  Undo (Ctrl+Z) が有効なうちに気づかずリロード/タブを閉じても、次回起動時に一度だけ復元を確認

### 出力
- PNG エクスポート (2x 解像度、可視領域自動クロップ、32px パディング)
- SVG エクスポート (ベクター、属性は全てエスケープ済みで安全)
- PDF エクスポート (ブラウザ印刷経由)
- エクスポートメニュー (ADR-0007): PNG ボタン隣のシェブロンから PNG/SVG/PDF/.board に
  加えて **.excalidraw / .drawio** も選択可能。読み込みはファイルピッカー /
  drag-drop / 貼り付けで、`.board` 以外に `.excalidraw` / `.drawio` / `.svg` /
  画像にも対応する (詳細は下記「データの持ち出しと互換性」)

### PWA / オフライン
- インラインマニフェスト + Service Worker
- 初回ロード後、完全オフライン動作
- ホーム画面追加可 (モバイル)
- iOS ノッチ / ホームインジケータのセーフエリア対応 (`viewport-fit=cover` + `env(safe-area-inset-*)`)

### 表示
- テーマ手動トグル (ADR-0012): トップバーのアイコンボタンで自動(OS追従) → ライト →
  ダーク → 自動を循環。選択は次回起動後も保持
- 言語手動トグル (ADR-0014): トップバーのアイコンボタンで日本語⇄English を切替。
  選択は次回起動後も保持。ヘルプ・ツールバー・検索ボックス等 UI 全体が即座に追従
- 全機能キーボード操作可能(ツール切替・描画・選択・整列・エクスポート等、マウス
  操作の代替経路がすべて存在する — `role="application"` のキャンバス自体も含む)
- ARIA ラベル完備
- WCAG AAA カラーコントラスト (テキスト 18:1+)、フォーカスリング等の UI 指標も
  両テーマで WCAG 非テキストコントラスト基準 (3:1) を満たすよう検証済み
  (`docs/a11y-audit-2026-07.md`)
- `prefers-reduced-motion` / `prefers-color-scheme` 対応
- 日本語・英語自動検出 (`navigator.language`)。ツールバー等の `aria-label`/`title` も
  ロケールに追従 (v1.7.63 — それ以前は英語固定)、SR 専用 live region でツール切替・
  ズーム・反転・ロック・回転もアナウンス。手動でも切替可能 (ADR-0014、上記「表示」参照)
- **既知の構造的制約**: 上記は「ツールをキーボードで操作できる」ことを指し、
  「キャンバスに描いた内容がスクリーンリーダーから読める」ことは意味しない。
  canvas は単一のビットマップとして描画されるため、実際に描いた図形・文字列は
  他の canvas ベース描画ツールと同様に補助技術からは本質的に不可視。これは
  修正対象のバグではなく、この種のツールに共通する構造的な限界として記載する。

## データの持ち出しと互換性 / Data portability & compatibility

Board のデータはあなたのもの — 他の道具へ持って出せること・持って来れることを、
実測で確認した範囲で明示する。

### 書き出し (エクスポートメニュー / 右クリック)

| 形式 | 開ける場所 | 備考 |
|---|---|---|
| `.board` | Board | Board 独自の JSON (全ページ・全図形)。完全なバックアップ |
| `.excalidraw` | Excalidraw | Excalidraw の標準形式 (現在のページのみ)。向こうで編集でき、Board への再読み込みも可能 |
| `.drawio` | diagrams.net (draw.io) | 標準の mxfile (非圧縮、全ページを diagram として出力)。向こうで編集でき、Board への再読み込みも可能 |
| `.svg` | ほぼ全ての画像・図版ツール | 標準 SVG (見た目を保持)。Board の書き出しにはシーンが埋め込まれ、Board で開くとそのまま復元される。他の道具の SVG の再読み込みは図形への分解になる (下記) |
| `.png` | どこでも | 画像用。Board の書き出しにはシーンが埋め込まれ、Board で開くと編集可能なボードとして復元される |
| PDF | どこでも | 印刷用。再編集はできない |

### 読み込み (ファイルピッカー / ドラッグ&ドロップ / 貼り付け)

- `.board` — Board のバックアップを復元する
- `.excalidraw` — Excalidraw で作ったファイルを、編集可能な図形として読み込む
  (未知の要素・削除済み要素は読み飛ばす)
- `.drawio` / `.dio` — draw.io のファイル。既定の圧縮保存形式にも対応し、
  複数ページは Board の複数ページになる
- `.svg` — rect / circle / ellipse / line / polyline / polygon / path / text /
  image の基本図形を編集可能な図形に変換する (複雑な効果は近似になる)
- Board が書き出した PNG / SVG — ファイル内に埋め込まれたシーンから、
  編集可能なボードとして復元する (埋め込みが壊れている場合は理由を表示して
  失敗する)。画像として送ることが、そのままボードを送ることになる
- 画像ファイル — そのままキャンバスへ。プレーンテキストはテキスト図形に、
  表計算から貼った TSV は付箋のグリッドになる

### 互換でないもの・劣化するもの

- **tldraw の形式 (.tldr / JSON スナップショット) は読み書きできない。**
  tldraw へ渡す場合は SVG か PNG で渡すこと。Miro などクラウド専用サービスの
  形式も同様に読み書きできない
- `.excalidraw` 書き出し: 非表示の図形は含まれない (Excalidraw に非表示の概念が
  ないため)。手描き風の粗さ (roughness) は再現されず、ハッチ等の一部装飾は
  近似に落ちる
- `.drawio` 書き出し: ペンの軌跡は折れ線に近似される
- 他の道具で作った `.svg` を Board に読み戻すと、ラベルは独立したテキスト
  図形になるなど、構造は元の図形どおりには戻らない (Board 自身が書き出した
  SVG は埋め込みシーンから元の図形どおりに復元される)。完全なバックアップ
  が必要なら `.board` を使うこと
- 共有リンク (`#...`) は Board 専用で、他の道具では開けない

Your data stays yours: export to Excalidraw (`.excalidraw`) or draw.io
(`.drawio`) and keep editing there, bring files from both back into Board,
or fall back to SVG/PNG anywhere. PNG/SVG files exported from Board embed
the scene and reopen in Board as the editable board itself; the full
backup format is Board's own `.board` (JSON). tldraw and Miro formats are
not supported.

## キーボード / Shortcuts

| キー | 動作 | キー | 動作 |
|---|---|---|---|
| `V` | 選択 | `⌘Z` | 戻す |
| `H` / `Space` | パン | `⌘⇧Z` | 進む |
| `P` | ペン | `⌘A` | 全選択 |
| `R` | 矩形 | `⌘C/V/X` | コピー/貼付/切取 |
| `O` | 楕円 | `⌘D` | 複製 |
| `A` | 矢印 | `⌫` | 削除 |
| `L` | 直線 | `⌘+/−/0` | ズーム |
| `T` | テキスト | `⇧1` | フィット |
| `N` | 付箋 | `⌘E` | PNG出力 |
| `F` | フレーム | `⌘⇧E` | SVG出力 |
| `E` | 消しゴム | | |
| `G` | グリッド切替 | `⌘F` | 検索 |
| `M` | ミニマップ切替 | `Tab` | 図形を巡回 |
| `⇧Tab` | 逆順に巡回 | `⇧H` | 左右反転 |
| `⇧V` | 上下反転 | `,` / `.` | 回転 ±15° |
| `⌘G` / `⌘⇧G` | グループ / グループ解除 | `Enter` | 中央に作成 / 選択中の図形を編集 (ADR-0013) |
| `⌥C` / `⌥V` | スタイル複製 / 適用 | `↑↓←→` | 移動 (⇧:10px) |
| `⌥↑↓←→` | リサイズ (⇧:×10) | `Esc` | 選択解除 |
| `⌥B` | スケッチ整形 | `?` | ヘルプ |

## アーキテクチャ / Architecture

単一HTML、外部依存ゼロ、Clean Architecture:

```
  Input (pointer/keyboard/wheel)
    ↓
  Tools (pen/shape/select/eraser/text/hand)
    ↓
  Store (op-log, undo/redo = Command pattern)
    ↓
  State (single source of truth)
    ↓
  Render (RAF loop, Canvas2D, world↔screen transform)
    ↓
  Persist (IndexedDB, debounced 500ms)
```

### 設計哲学

- **Carmack**: RAF 単一ループ、DPR 対応、spatial tolerance による hit test、必要最小限の invalidate
- **Martin**: 層分離。Render は State を読むのみ、State 変更は Store 経由のみ
- **Pike**: 単一HTML、小さな API、op-log が唯一の真実 (sync 拡張容易)

### op-log 型

```js
{op:'add', shape}                      // 追加
{op:'del', shapes:[...]}               // 削除
{op:'upd', id, before, after}          // 汎用変更
{op:'move', ids:[...], dx, dy}         // 平行移動
{op:'z', id, from, to}                 // 配列順の移動
{op:'zorder', before:[...], after:[...]} // z順序 (前面/背面/一段前後) — {id,z} スナップショット
{op:'group', ids, gid} / {op:'ungroup', ids, gids}  // グループ
{op:'align', before:[...], after:[...]}  // 整列
{op:'clear', shapes:[...]}             // 全消去
```

各 op が **可逆**。`_apply(op, forward)` で `forward=false` を渡せば完全に逆操作できる
(z 順序やグループ・整列も含め、テストで往復を検証)。これが Phase 2 の CRDT ベースになる。

## ロードマップ / Roadmap

| Version | 内容 | 到達度 |
|---|---|---|
| v1.0 | MVP: 7tools / undo / IDB / PNG / PWA / i18n ja-en / WCAG AAA | ✅ 70点 |
| v1.1 | P2P sync (WebRTC DataChannel + BroadcastChannel + CRDT clock) | ✅ 80 |
| v1.2 | SVG/PDF export, 画像インポート (drag-drop / paste), 付箋 | ✅ 87 |
| v1.3 | グリッドスナップ, z 順序, 整列 | ✅ |
| v1.4 | ミニマップ, フォーマットペインター, PDF | ✅ |
| v1.5 | リサイズハンドル, グループ | ✅ |
| v1.6 | フレーム + プレゼンモード, 不透明度, a11y 強化 (WCAG 2.2) | ✅ 92点 |
| v1.7 | コネクタ束縛・ラベル (ADR-0003), 回転, レーザーポインタ, fractional-index z順序 (ADR-0001), per-property LWW 同期 (ADR-0002), 自己上書き保護 (ADR-0004), ミニマップ表示切替, 大規模な堅牢性強化 (remote-op検証・DoS上限・undo整合性) | ✅ **95点** |
| **v1.8+** (now) | **製品判断確定 (`docs/research-improvements.md` §3.9, 2026-07-01)**: Board は「速い・私的・使い捨ての単独スケッチ」を選択。マルチページ/複数ボード・identity前提のコラボは対象外(この判断を覆さない限り着手しない)。単独体験の研磨としてスケッチ整形 (ADR-0005, Alt+B) を実装済み。残りはパフォーマンス最適化・a11y外部監査 | 進行中 |
| v2.0 | 上記の残り: a11y 外部監査通過, dirty-rect パフォーマンス最適化 | 見直し中 |

## セキュリティ / Security

- CSP 相当 (外部リソースロードなし)、`innerHTML =` を一切使用しない (CI が grep で強制)
- XSS 耐性: SVG / PDF エクスポートの属性値も全て `_esc` でエスケープ、画像は `data:image/` のみ許可
- 受信 op は型 allow-list + shape 検証で防御 (不正な peer からの破損を防ぐ)
- ローカル保存のみ。同期は手動シグナリングの WebRTC / 同一オリジンの BroadcastChannel
- **共有リンクは既定で E2E 暗号化** (ADR-0015): `#b=e:` の中身は AES-256-GCM 暗号化済みで、
  復号鍵はリンクのフラグメント内 (`&k=`)。URL fragment はサーバーに送信されないため、
  中間者・ホスティング先は内容を読めない。**リンク自体が資格情報**になる点は変わらない —
  リンクを知る人は全員内容を開けるため、リンクの取り扱いには注意すること。
  チェックボックスを外すと従来の平文リンク (`z:`/`j:`) でも発行できる

将来 (P2P sync 強化時):
- WebRTC DataChannel + AES-GCM E2E 暗号化 (DTLS トランスポート)
- 署名付き op-log (各 peer の公開鍵で検証)

## 開発 / Development

```bash
git clone https://github.com/shizukutanaka/Board
cd Board
# 開発サーバー不要。ブラウザで index.html を開くだけ。
# デスクトップアプリとして動かす場合: npm install && npm start
# Live Server 等を使う場合:
npx serve .
```

### 貢献

- Issue / PR 歓迎
- 外部依存の追加は慎重に (単一ファイル原則 — 外部 `<script src>` / `<link href>` は不可)
- サイズはハード上限なし (2026-06-13 に gzip 44KB 予算を撤去)。指針として小さく保つが、
  整合性・正しさを優先してよい。暴走防止に raw 563KB (576,512 bytes) の緩い上限のみ残す
  (現状 raw ~563KB / gzip ~192KB / brotli ~157KB)。サイズが動いたら上のバッジも更新すること —
  ±10% を超えると `test.mjs` が落ちる
- `node test.mjs` を通すこと (CI が presence + behavioural テストを実行)

## ライセンス / License

MIT. 商用利用可、改変可、再配布可。

## クレジット / Credits

設計方針: John Carmack (performance-first) · Robert C. Martin (clean architecture) · Rob Pike (simplicity)。

競合の優れた点から学んだ: Excalidraw (E2E, no sign-up), tldraw (infinite canvas SDK), Miro (collaboration UX)。

Board はそれらを複雑さなしで実現することを目指す。

All projects at a glance: [Project Portal](https://muse.ai/s/project-portal-bf6avrxu7xyfxl/6PgvpkK4Nn1DPotxc3edgYXaYZgDC5_LeWpXkf1wsrg)
