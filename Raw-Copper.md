# 銅鉱石 (Raw Copper)

`minecraft:raw_copper`

## 基本ステータス

| 項目 | 値 |
|---|---|
| tier | 1 |
| hardness | 650 |
| cut | 0 |
| carat | 2.1 |
| clarity | 1.5 |
| category | metal, copper, raw_ore |
| traits | なし |
| crack_result | なし |
| color | なし（無着色） |

## 特徴

- `raw_ore` カテゴリを持つ「原石」系結晶の一つ。ツールにこの結晶が含まれると、通常の耐久計算（`tier×128 + Σhardness`）ではなく、**原石バッテリーモード**（`Σhardness` のみを1充填分の耐久上限として扱う）に切り替わる。
- 耐久が尽きると、原石バッテリーモードでスタックを1個消費して全回復する。
- cut・clarity ともに他の結晶と比べて低め（攻撃力・採掘速度への寄与はほぼ無い）。ステータス寄与よりも「大量に確保しやすい耐久源」としての役割が主。
- カテゴリ「metal (金属)」: 同じカテゴリの結晶をツールにもう1つ組み合わせるとセット効果 — 耐久値計算に1.2倍の補正（設計上の想定効果。現状のコード実装ではまだ有効化されていません）

## 入手方法

- 銅の原石（`minecraft:raw_copper`）を採掘して入手。

## 関連

- [Raw-Iron](Raw-Iron)
- [Raw-Gold](Raw-Gold)
