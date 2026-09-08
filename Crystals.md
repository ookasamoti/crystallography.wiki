# Crystals

## パラメーター

- **ティア**：採掘ティア
- **硬度 (hardness)**：耐久値
- **カット (cut)**：攻撃力に寄与
- **カラット (carat)**：エンチャントの上限値などに寄与
- **純度 (clarity)**：採掘速度や攻撃速度、クールタイムなどに寄与
- **カテゴリ (category)**：大まかなカテゴリ。同カテゴリのものを2つツールに使うとセット効果が発現する
- **特性 (traits)**：素材ごとの特性
- **crack_result**：結晶を割ったときに手に入るアイテムと個数

stats JSON の例：

```json
{
  "item": "crystallography:pink_diamond",
  "tier": 3,
  "hardness": 512,
  "cut": { "min": 1.0, "max": 1.2 },
  "carat": { "min": 8, "max": 12 },
  "clarity": { "min": 8.0, "max": 9.6 },
  "category": "jewel",
  "traits": [ "diamond", "pinky" ],
  "crack_result": { "item": "minecraft:diamond", "count": 1 },
  "color": "#FF74E9"
}
```

## ステータス値の対応（実装）

下表の値は base 値で、stats JSON では次のレンジに展開される（ツール性能への寄与も併記）。

| base 値 | stats JSON でのレンジ | ツール性能への寄与 |
|---|---|---|
| durability | `hardness`（整数・固定） | 3結晶の合計がツール耐久に加算（`tier*128 + Σhardness`） |
| damage | `cut { min: 表/3, max: 表×0.4 }` | 3結晶の合計がツール攻撃力（満強化で表×1.2） |
| speed | `clarity { min: 表, max: 表×1.2 }` | 3結晶の平均がツール採掘速度（満強化で表×1.2） |
| max enchantment | `carat { min: 表−4, max: 表 }`（整数・強化不可） | 結晶ごとのシジル予算 |
| color | 着色 `#RRGGBB`（下表 color 列） | — |
| mining level | `tier`（整数） | — |

> **強化システム**（使用に応じて speed/damage が max へ成長する仕組み）は未実装。レンジは base(min)/cap(max) として用意済み。

## 結晶一覧

| name | category | cut | carat | clarity | tier |
|---|---|---|---|---|---|
| [銅鉱石](Raw-Copper)<br>`raw_copper` | metal, copper, raw_ore | 0.3 | 1 | 4 | 1 |
| [鉄鉱石](Raw-Iron)<br>`raw_iron` | metal, iron, raw_ore | 0.6 | 1 | 5 | 1 |
| [金鉱石](Raw-Gold)<br>`raw_gold` | metal, gold, raw_ore | 0.2 | 1 | 10 | 1 |
| [黄銅鉱](Chalcopyrite)<br>`chalcopyrite` | metal | 0.3 - 0.5 | 4 - 8 | 5 - 6 | 1 |
| [磁鉄鉱](Magnetite)<br>`magnetite` | metal | 0.6 - 0.8 | 5 - 9 | 6 - 7.2 | 2 |
| [黄鉄鉱](Pyrite)<br>`pyrite` | metal | 0.6 - 0.8 | 7 - 11 | 6 - 7.2 | 2 |
| [石炭](Anthracite)<br>`anthracite` | stone | 0.2 - 0.5 | 4 - 8 | 4 - 4.8 | 0 |
| [金](Gold)<br>`gold` | metal | 0.2 - 0.4 | 9 - 13 | 12 - 14.4 | 0 |
| [ブルートゴールド](Brute-Gold)<br>`brute_gold` | metal | 1 - 1.4 | 9 - 13 | 12 - 14.4 | 0 |
| [青氷結晶](Blue-Ice-Crystal)<br>`blue_ice_crystal` | crystal | 0.4 - 0.7 | 5 - 9 | 4 - 4.8 | 0 |
| [プリズマリンクリスタル](Prismarine-Crystal)<br>`prismarine_crystal` | crystal | 0.5 - 0.8 | 7 - 11 | 5 - 6 | 2 |
| [レッドストーン](Redstone)<br>`redstone` | stone | 0.6 - 0.9 | 7 - 11 | 6 - 7.2 | 2 |
| [ラピスラズリ](Lapis-Lazuli)<br>`lapis_lazuli` | jewel | 0.2 - 0.4 | 8 - 12 | 5 - 6 | 1 |
| [アメジスト](Amethyst)<br>`amethyst` | quartz | 0.2 - 0.5 | 7 - 11 | 4 - 4.8 | 1 |
| [ダイヤモンド](Diamond)<br>`diamond` | jewel | 1 - 1.2 | 8 - 12 | 8 - 9.6 | 3 |
| [ピンクダイヤモンド](Pink-Diamond)<br>`pink_diamond` | jewel | 1 - 1.2 | 8 - 12 | 8 - 9.6 | 3 |
| [ブラックダイヤモンド](Black-Diamond)<br>`black_diamond` | jewel | 1.1 - 1.3 | 8 - 12 | 8 - 9.6 | 4 |
| [エメラルド](Emerald)<br>`emerald` | jewel | 0.8 - 1.2 | 8 - 12 | 8 - 9.6 | 3 |
| [トラピッチェエメラルド](Trapiche-Emerald)<br>`trapiche_emerald` | jewel | 1 - 1.2 | 8 - 12 | 8 - 9.6 | 3 |
| [ネザークォーツ](Nether-Quartz)<br>`nether_quartz` | quartz | 0.8 - 1.1 | 6 - 10 | 6 - 7.2 | 2 |
| [グロウストーン](Glowstone)<br>`glowstone` | stone | 0.2 - 0.6 | 5 - 9 | 7 - 8.4 | 1 |
| [ウィザーローズクォーツ](Wither-Rose-Quartz)<br>`wither_rose_quartz` | quartz | 1.3 - 1.6 | 9 - 13 | 10 - 12 | 4 |
| [ブレイズクリスタル](Blaze-Crystal)<br>`blaze_crystal` | crystal | 0.4 - 0.8 | 5 - 9 | 7 - 8.4 | 2 |
| [ブリーズクリスタル](Breeze-Crystal)<br>`breeze_crystal` | crystal | 0.4 - 0.8 | 5 - 9 | 7 - 8.4 | 2 |
| [エンドクリスタル](End-Crystal)<br>`end_crystal` | crystal | 0.5 - 0.8 | 6 - 10 | 9 - 10.8 | 3 |
| [エンダーパール](Ender-Pearl)<br>`ender_pearl` | pearl | 0.3 - 0.7 | 6 - 10 | 5 - 6 | 1 |
| [シュルカーパール](Shulker-Pearl)<br>`shulker_pearl` | pearl | 0.5 - 0.8 | 9 - 13 | 7 - 8.4 | 2 |
| [黒曜石](Obsidian)<br>`obsidian` | stone | 0.9 - 1.1 | 5 - 9 | 8 - 9.6 | 4 |
| [黒曜石の涙](Obsidian-Tear)<br>`obsidian_tear` | stone | 1 - 1.2 | 7 - 11 | 8 - 9.6 | 4 |
| [振管石(ソナーシャード)](Sonar-Shard)<br>`sonar_shard` | stone | 1.1 - 1.6 | 9 - 13 | 11 - 13.2 | 4 |
| [トライコア](Trident-Core)<br>`trident_core` | pearl | 1.1 - 1.4 | 10 - 14 | 8 - 9.6 | 3 |
| [ヘビーコア](Heavy-Core)<br>`heavy_core` | pearl | 1.3 - 1.6 | 10 - 14 | 8 - 9.6 | 4 |

## カテゴリ（セット効果）

ツールに同カテゴリの結晶が2つ存在するとセット効果が発動する。

| カテゴリ | セット効果 |
|---|---|
| metal(金属) | 耐久値計算に1.2倍の補正 |
| quartz(水晶) | 攻撃力計算に1.2倍の補正 |
| stone(石) | 水晶・結晶のセット効果にカウントできる |
| jewel(宝石) | エンチャントの上限値に1.2倍の補正 |
| crystal(結晶) | 採掘速度計算に1.2倍の補正 |
| pearl(真珠) | クールタイム計算に1.2倍の補正 |

## シジル

エンチャント本をクラフトすることでエンチャントをバラした「シジル」という紙片を手に入れる。結晶とシジルを金床で合成し、シジルのコストが結晶のカラット (carat) を上回らない限り、結晶にシジルを付与する。

| 名前 | name/id | クラフト元 | 取得元エンチャント本 | 付与内容 |
|---|---|---|---|---|
| 剛力 | force | 黒曜石 | 攻撃力・射撃ダメージ増加 | 剣/斧/短剣/槍：攻撃力(5)<br>弓/クロスボウ：射撃ダメージ増加(5) |
| 浄化 | smite | — | アンデッド特攻 | 剣/斧/短剣/槍：アンデッド特攻(5) |
| 燻煙 | fumigate | — | 虫特攻 | 剣/斧/短剣/槍：虫特攻(5) |
| 制圧 | quell | エメラルド | — | 剣/斧/短剣/槍：ピリジャー特攻(5) |
| 水棲 | aquatic | カメの甲羅 | 水中呼吸・水中歩行・激流 | ヘルメット：水中呼吸(3) |
| 火炎 | flame | ブレイズロッド<br>ブレイズクリスタル(3) | 火属性・フレイム・火炎耐性 | 剣/斧/短剣/槍：火属性(2)<br>弓/クロスボウ：フレイム(2)<br>チェストプレート：火炎耐性(4) |
| 蒼炎 | wisp | — | ソウルスピード・ソウルフレイム(炎を青炎に) | ブーツ：ソウルスピード(3)<br>剣/斧/短剣/槍/弓/クロスボウ：ソウルフレイム(1) |
| 凍結 | frost | 青氷 | 氷渡り | ブーツ：氷渡り(2)<br>剣/斧/短剣/槍：鈍化(2) |
| 颶風 | gale | ブリーズロッド<br>ブリーズクリスタル(3) | ノックバック・パンチ・飛び道具耐性・ウィンドバースト | 剣/斧/短剣/槍：ノックバック(2)<br>弓：パンチ(2)<br>防具：飛び道具耐性(4)<br>メイス：ウィンドバースト(3) |
| 招雷 | channeling | — | 招雷 | トライデント：招雷(1) |
| 緩衝 | cushion | — | 落下耐性 | ブーツ：落下耐性(4) |
| 加護 | grace | — | 幸運・ドロップ増加・宝釣り | ツルハシ/斧/クワ/シャベル：幸運(3)<br>剣/斧/短剣/槍：ドロップ増加(3)<br>釣り竿：宝釣り(3) |
| 繊細 | steady | 振管石 | シルクタッチ | ツルハシ/斧/クワ/シャベル：シルクタッチ(1)<br>剣/斧/短剣/槍：抽出(3) |
| 刺突 | pierce | プリズマリンクリスタル | 刺の鎧・防具貫通・貫通・水棲特攻 | 防具：刺の鎧(3)<br>剣/斧/メイス：防具貫通<br>弓/クロスボウ：貫通<br>槍：水棲特攻 |
| 突進 | surge | — | 突進・激流 | 槍：突進<br>トライデント：激流 |
| 加速 | haste | — | 効率強化・入れ食い・高速装填・水中採掘 | ツルハシ/斧/クワ/シャベル：効率強化(5)<br>釣り竿：入れ食い(3)<br>弓/クロスボウ：高速装填(3)<br>ヘルメット：水中採掘(1) |
| 広範 | sweep | — | 範囲ダメージ増加・拡散 | 剣：範囲ダメージ増加(3)<br>弓/クロスボウ：拡散(2) |
| 硬化 | guard | — | ダメージ軽減 | 防具：ダメージ軽減(4) |
| 爬行 | creep | — | スニーク速度上昇 | ブーツ：スニーク速度上昇(3) |
| 無限 | infinity | — | 無限 | 弓/クロスボウ：無限(1) |
| 忠誠 | loyalty | — | 忠誠 | トライデント：忠誠(1) |
| 重撃 | density | — | 重撃 | メイス：重撃(5) |
| 耐久 | unbreaking | — | 耐久力 | ツールロッド/ツールワンド：耐久力(3) |
| 修繕 | mending | — | 修繕 | ツールロッド/ツールワンド：修繕(2) |

シジルのコストは、そのシジルが付与するエンチャントの最大レベル（上表「付与内容」の括弧内の数値の最大値）によって決まる。

| 最大レベル | コスト |
|---|---|
| 1 | 3 |
| 2〜3 | 2 |
| 4〜 | 1 |

結晶へ付与する際、このコストが結晶のカラット (carat) から消費される。
