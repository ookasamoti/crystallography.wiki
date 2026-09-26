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
| traits | resonance, sonic, depborn |
| crack_result | なし |
| color | #18BBC4 |

## 特徴

- カテゴリ「stone (石)」: 同じカテゴリの結晶をツールにもう1つ組み合わせるとセット効果 — 水晶・結晶のセット効果にカウントできる（設計上の想定効果。現状のコード実装ではまだ有効化されていません）
- **共振**：採掘した周囲の同系統ブロックを連鎖採掘する（ツルハシ：鉱石、斧：原木、シャベル：シャベル適正ブロック、クワ：クワ適正ブロック）（特性 (traits) による効果。✅実装済み：Lvに応じて半径拡張。詳細は[Crystals](Crystals)を参照）
- **振撃**：弓：チャージ時間を二倍にし、ウォーデンの衝撃波を発射する／近接：アーマー貫通ダメージ（特性 (traits) による効果。✅実装済み：近接時は防具によるダメージ軽減量を30%無効化する、近似ではない防具貫通。詳細は[Crystals](Crystals)を参照）
- **深層棲物**：深層岩グループ（深層岩本体・その加工品・深層岩鉱石）の採掘速度に補正（特性 (traits) による効果。✅実装済み。詳細は[Crystals](Crystals)を参照）

## 入手方法

- ウォーデンからドロップ。

## 関連

- [Obsidian](Obsidian)
- [Obsidian-Tear](Obsidian-Tear)
