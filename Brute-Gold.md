# ブルートゴールド (Brute Gold)

`crystallography:brute_gold`

## 基本ステータス

| 項目 | 値 |
|---|---|
| tier | 0 |
| hardness | 256 |
| cut | 1 - 1.4 |
| carat | 9 - 13 |
| clarity | 12 - 14.4 |
| category | metal |
| traits | golden, bandit |
| crack_result | minecraft:raw_gold ×5 |
| color | #C98A2E |

## 特徴

- カテゴリ「metal (金属)」: 同じカテゴリの結晶をツールにもう1つ組み合わせるとセット効果 — 耐久値計算に1.2倍の補正（設計上の想定効果。現状のコード実装ではまだ有効化されていません）
- **黄金**：幸運・ドロップ増加に補正（特性 (traits) による効果。✅実装済み：ブルートゴールドのみでは幸運/ドロップ増加+1で複数積んでも増えないが、[金](Gold)と組み合わせるとLv2＝+2になる。詳細は[Crystals](Crystals)を参照）
- **蛮族 (bandit)**：斧の攻撃力に補正（特性 (traits) による効果。✅実装済み：オノ限定で複数付けても+2固定。詳細は[Crystals](Crystals)を参照）
- ラピダリーアンビルで割ると minecraft:raw_gold ×5 を入手できる。

## 入手方法

- ピグリンブルートからドロップ。

## 関連

- [Gold](Gold)
