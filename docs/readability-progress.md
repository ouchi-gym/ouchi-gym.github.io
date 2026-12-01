# 読みやすさの部品 導入の進み具合（2026-12-01 開始）

試作: sites/desk-lab/src/content/articles/standing-desk-comparison.md
やること: quickPicks・flow（比較記事）・:::note/point/warning/check/details・長段落の分割・updated 2026-12-01。
新しい事実は足さない。1本ごとに npm run build。

| # | 記事 | 状態 | quickPicks | flow | 囲み枠など | ビルド |
|---|---|---|---|---|---|---|
| 1 | treadmill-mansion-comparison | 完了 | 3行 | 4問（導入直後） | note・point・details×2・check・warning | ⚠️なし |
| 2 | running-pad-handleless-storage | 完了 | 3行 | 3問（選び方の節の末尾） | note・point×4・details×2・check・warning | ⚠️なし |
| 3 | fitness-bike-load-noise-comparison | 完了 | 3行 | 3問（負荷方式の節の末尾） | note×2・point・details×2・check・warning | ⚠️なし |
| 4 | spin-bike-mansion-comparison | 完了 | 3行 | 2問（選択肢型、選び方の節の末尾） | note×2・point・details×2・check・warning | ⚠️なし |
| 5 | stepper-mansion-comparison | 完了 | 3行 | 2問（選択肢型、選び方の節の末尾） | note×2・warning×3・point×2・details×2・check | ⚠️なし |
| 6 | rowing-machine-mansion-comparison | 完了 | 3行 | 2〜3問（負荷方式の節の末尾） | note×3・point×2・warning×2・details×2・check | ⚠️なし |
| 7 | recumbent-bike-comparison | 完了 | 3行 | 2問（違いの節の末尾） | note×2・warning×2・point×2・details×3・check | ⚠️なし |
| 8 | cross-trainer-ceiling-height-comparison | 完了 | 3行 | 2問（選択肢型、選び方の節の末尾） | note・warning×3・point×3・details×4・check | ⚠️なし |
| 9 | mansion-soundproof-mat-guide（guide） | 完了 | 3行 | 2〜3問（選び方の節の冒頭） | point×2・note・details・check | ⚠️なし |
| 10 | treadmill-vs-fitness-bike-mansion（guide） | 完了 | 3行 | 3問（早見表の直後） | note・point×2・details×2・check | ⚠️なし |

## 全体メモ（2026-12-01 完了）
- 10本すべて完了。最後の npm run build で ⚠️ なし。updated はもともと全記事 2026-12-01。
- 文の削除は基本的になし。例外として3か所で、要点の1文を囲み枠の見出しに移した（本文からはその文を外した。ランニングパッド「薄さと収納時の床の小ささは別の性能」、ステッパー「最大使用者体重は価格と比例しない」、マット「厚ければよいとは限らない」）。
- :::note の「数値は公開値と編集部の計算で、測定値ではない」は、各記事末尾の※行と同じ内容（新しい主張ではない）。
- 防振マットの記事は、設置手順の 5・6（後方の安全スペース、電源コード）が安全に関わるが、手順の順番を保つため :::warning にしていない。
- commit/push は未実施（社長レビュー待ち）。
