# 銅鉱石 (Raw Copper)

`minecraft:raw_copper`

> このページは個別結晶ページのフォーマット試作です。他の結晶のページはまだこの形式に揃えていません（[Crystals](Crystals) 側にデータのみ保持しています）。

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
- 入手元は `minecraft:raw_copper`（銅の原石）そのもの。

## 入手方法

- 銅の原石を採掘して入手。

## 関連

- [Raw-Iron](Raw-Iron)
- [Raw-Gold](Raw-Gold)
