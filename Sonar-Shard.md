# 振管石(ソナーシャード) (Sonar Shard)

`crystallography:sonar_shard`

## 基本ステータス

| 項目 | 値 |
|---|---|
| tier | 4 |
| hardness | 1024 |
| cut | 1.1 - 1.6 |
| carat | 9 - 13 |
| clarity | 11 - 13.2 |
| category | stone |
| traits | resonance, sonic |
| crack_result | なし |
| color | #18BBC4 |

## 特徴

- カテゴリ「stone (石)」: 同じカテゴリの結晶をツールにもう1つ組み合わせるとセット効果 — 水晶・結晶のセット効果にカウントできる（設計上の想定効果。現状のコード実装ではまだ有効化されていません）
- **共振**：採掘時、周囲の同系統のブロックにソナーをリレーする（特性 (traits) による想定効果だが、具体的な結果を仕様として定義しきれず❌未実装。詳細は[Crystals](Crystals)を参照）
- **振撃**：アーマー貫通ダメージ（特性 (traits) による効果。✅実装済み：防具によるダメージ軽減量を30%無効化する、近似ではない防具貫通。詳細は[Crystals](Crystals)を参照）

## 入手方法

- ウォーデンからドロップ。

## 関連

- [Obsidian](Obsidian)
- [Obsidian-Tear](Obsidian-Tear)
