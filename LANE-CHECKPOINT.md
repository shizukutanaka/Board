# LANE-CHECKPOINT — board-restore-import-inventory

状態: 完了

- 2026-12-15: 作業ツリー `lane/board-restore-import-inventory`、起点 `main 59cd0b9`。前回中断時点で `test.mjs` に ADR-0797 の negative-first テストのみ追加済み、本体未修正だった。
- 棚卸し完了: `Persist.restoreBackup`、`svgToShapes/importSvgText`、`excToShapes/importExcText`、`drawioToShapes/importDrawioText`（単ページ/複数ページ/圧縮再帰）を実測。`.board` 系3経路は ADR-0796 で警告済みのため未変更。TSV/平文ペーストは空セル省略が ADR-0273 の仕様で、内部生成図形は validShape 落ちしないため対象外。
- 是正完了: restoreBackup は validShape 脱落数を数えて成功トーストを `importDropped` 警告へ差替え。SVG/Excalidraw/drawio は変換後候補の validShape 脱落数を `_validDrop` で保持し、import 成功通知を同じ警告へ差替え。drawio 複数ページは図形単位の脱落を集約し、壊れたページも数える。圧縮 drawio は一部 inflate 失敗ページ数を再帰呼び出しへ引き渡して警告へ合算。
- 検証完了: negative-first は restoreBackup で 1073 pass / 1 fail、drawio 壊れたページで 1077 pass / 1 fail、圧縮 drawio 部分 inflate 失敗で 1077 pass / 1 fail（いずれも修正前は ok）。起点 `59cd0b9` に対する `/tmp` negative-control でも旧来の ok 通知を確認。最終 `node test.mjs` は **3139 pass / 0 fail**。size は 576500 raw / 196926 gzip / 160164 brotli。
- 記録完了: `docs/ADR-0797-restore-conversion-dropped-shapes-warning.md`、`CHANGELOG.md`、`REPORT.md` を更新。対象追加カバレッジは 46 behavioural asserts + 4 static checks。
- PR は作らない。
