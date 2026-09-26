# エンダーパール (Ender Pearl)

`crystallography:ender_pearl`

## 基本ステータス

| 項目 | 値 |
|---|---|
| tier | 1 |
| hardness | 128 |
| cut | 0.3 - 0.7 |
| carat | 6 - 10 |
| clarity | 5 - 6 |
| category | pearl |
| traits | ender |
| crack_result | なし |
| color | #19A38C |

## 特徴

- カテゴリ「pearl (真珠)」: 同じカテゴリの結晶をツールにもう1つ組み合わせるとセット効果 — クールタイム計算に1.2倍の補正（設計上の想定効果。現状のコード実装ではまだ有効化されていません）
- **エンダー**：遠距離攻撃のヒットした場所にプレイヤーをテレポートさせる（エンダーパールの効果）、mobにヒットした場合は相互の位置を入れ替える（特性 (traits) による効果。✅実装済み：着弾時点での射手の持ち物を見て判定するため、発射後に武器を持ち替えた場合などは近似となる。詳細は[Crystals](Crystals)を参照）

## 入手方法

- エンダーパールを使用（エンダーマンからドロップ）。

## 関連

- [Shulker-Pearl](Shulker-Pearl)
- [Trident-Core](Trident-Core)
