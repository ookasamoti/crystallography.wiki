> **⚠️ 開発メモ（Dev Notes）**
> このページは利用者向けドキュメントではなく、実装の設計判断・内部アーキテクチャ・既知の制限事項を記録した開発者向けメモです。プレイ方法を知りたい方は [Home](Home) を参照してください。内容は開発の進行に伴って変わります。

---

## アーキテクチャ概要

- **ツールベース (`ToolRod` / `ToolWand`)**：`ToolLoadout`（form + 結晶3枠 + stats + 耐久値）を複数保持する。アクティブなロードアウトの stats/耐久値/モデルをアイテムスタックへ都度反映する（`CrystalToolLogic#applyComputedStats`。共通ロジックは `ToolBase` から `CrystalToolLogic` へ切り出し済み、詳細は後述の「フォームの実体化」参照）。
- **結晶インベントリ**：各ツールベース（およびアミュレット）は、内部に NBT（`CUSTOM_DATA`）で保持する結晶インベントリ（`ToolInventory`）を持つ。ツールは tier ごとに容量が固定（6/9/12）、アミュレットは全部位固定3。
- **宝飾台 (Jewelry Table)**：円形ダイヤルUI（CENTER / TOOLS / CRYSTALS / REGISTRIES の4リング）で、フォーム選択 → 結晶3個選択 → 登録、という流れを行う。UI状態は `EMPTY / EDIT_CRYSTALS / FORM_SELECTED / AMULET` の4状態で管理（`AMULET` は後述のアミュレット防具専用）。
- **宝石彫刻台 (Lapidary Anvil)**：鉱石ブロック→結晶（crackOre）、結晶→クラック結果アイテム（crackGems）、シジル+結晶→結晶へのシジル付与（attachSigil）を行う。

## フォームの実体化（Item クラス分割）

初期実装ではロードアウトのフォームは `ToolRod`/`ToolWand` という2つの共有 Item クラスの上に成分（DataComponent）としてのみ存在し、`stack.is(ItemTags.PICKAXES)` のようなタグ判定が常に偽になる、弓/盾/トライデント等の「右クリック長押し」系ステートマシンをバニラのクラスから毎回手動移植しないと再現できない、という問題があった。

これを解消するため、**フォームごとに専用の登録済み Item クラス**（`common/item/tool/form/Crystal*.java`、14クラス）を用意し、アクティブなフォームが変わるたびに持ち手の `ItemStack` を新しい Item のインスタンスへ差し替える（`CrystalToolLogic.retarget`：`new ItemStack(newItem.builtInRegistryHolder(), count, componentsPatch)` で耐久値・結晶インベントリ等のスタック側データはそのまま引き継ぐ）方式に統一した。

- 実クラスが存在しないフォーム（ピッケル・長剣・スピア）は素の `Item` を継承
- それ以外は本物の vanilla クラスを継承：`CrystalAxe extends AxeItem`、`CrystalHoe extends HoeItem`、`CrystalShovel extends ShovelItem`、`CrystalMace extends MaceItem`、`CrystalBow extends BowItem`、`CrystalCrossbow extends CrossbowItem`、`CrystalShield extends ShieldItem`、`CrystalFishingRod extends FishingRodItem`、`CrystalSpyglass extends SpyglassItem`、`CrystalTrident extends TridentItem`、`CrystalShears extends ShearsItem`（設計doc上の「短剣」枠はハサミに変更）
- 各クラスは `isUnusable()`（破損／結晶欠落中）ガードを追加した上で、実際の挙動は必ず `super` へ委譲する。これにより弓/ボウガンの引き絞り、盾のガード、望遠鏡のズーム、トライデント/メイスの投擲・スマッシュ等が、バニラクラスの `use`/`releaseUsing` 実装からそのまま手に入る（データ上のフラグだけでは動かず、これらのメソッド実装自体が必要だった）
- 宝飾台での登録・`ToolCycleC2S`（ホットキー＋ホイールでの切り替え）の両方が、この retarget を経由するよう書き換え済み
- `instanceof ToolBase` 等の判定は、共通マーカーインターフェース `ICrystalTool`（`getTier()`/`getKind()`）ベースに統一した

## 耐久値システム

耐久値は**ロードアウト単位でプールされた1つの数値**として管理する（`tier*128 + Σhardness`）。個々の結晶が耐久値を持つわけではない（旧設計ドキュメントは結晶ごとの耐久管理を想定していたが、実装上の判断でロードアウト単位に変更した）。

状態は3種類：
- **normal**：使用可能
- **incomplete**：参照する結晶スロットのいずれかが空。stats/耐久値は欠落前の値を保持し、結晶が戻れば復帰する
- **broken (sticky)**：耐久値0。結晶を差し替えても自動では復帰しない

結晶を差し替えたときは、耐久値の「削れた分（絶対値）」を引き継いで再計算する（`ToolBase#reconcileLoadouts`）。

### 修繕（クラフト台レシピ）

修繕エンチャントが使えない時期の救済として、クラフト台でツールベース＋tier別の素材を1:1で組み合わせると、アクティブなロードアウトの耐久値を固定量回復できる（`ToolRepairRecipe`）。

- Tier1：木材（板材タグ）
- Tier2：金インゴット
- Tier3：黒曜石

回復量はバニラの木/鉄/ダイヤ「ツール」の耐久値の1/4を採用（`ToolMaterial.WOOD/IRON/DIAMOND.durability() / 4`）。

**設計上の注意**：回復方式は必ず「現在値へ固定量を加算し、現在の `stats.durability()` を上限にクランプ」する方式に限定している。満タン回復・割合回復にすると、一時的に高硬度の結晶へ差し替えてから修繕→元に戻す、という往復操作で耐久値を無限に水増しできてしまう（結晶差し替え時の耐久値引き継ぎが絶対値ベースのため）。

### 原石バッテリーモード

3つの結晶枠のいずれかに「原石系」（結晶JSONの `category` に `raw_ore` を含むもの。`minecraft:raw_iron` / `raw_gold` / `raw_copper` が該当）が入っていると、そのロードアウトは通常とは別方式の耐久システムに切り替わる。

- 耐久上限 = 原石自身の硬度 + 残り2枠の硬度（＝3枠合計の硬度。tier基礎値は乗らない）
- 耐久が尽きると、原石スタックを1個消費して全回復
- 原石スタックが尽きたら（消費できる原石が無くなったら）使用不可
- 充填が満タンでない状態の原石を取り外すと、追加で1個消費するペナルティがある（満タンの原石は無ペナルティで取り外せる）

## ツールの実態とバニラ挙動の整合

登録したロードアウトが「そのフォームらしく」動くよう、以下を修正済み：

- 採掘速度：以前はフォームに関わらず一律で速度ボーナスが乗ってしまっていた（例：剣が土を素手より速く掘れる）。バニラの `Tool` データコンポーネントの仕組み（対象タグに一致するブロックのみ速度ボーナス、それ以外は素手相当）に正しく乗せることで解消。
- 剣：クモの巣・竹に対するバニラ準拠の特殊速度ボーナスを追加。
- オノ：原木剥ぎ・銅の風化戻し・ミツロウ落としに対応。
- クワ：耕作に対応。
- シャベル：道の整地・焚き火の消火に対応。

いずれも NeoForge の `ItemAbility` / `getToolModifiedState` の仕組みに乗せて実装している。

## シジルシステム

エンチャント本のエンチャントを1つずつ「シジル」という紙アイテムへ分解し（`SigilFromBookRecipe`）、宝石彫刻台で結晶と合成して結晶へ付与する（`LapidaryAnvilOperations#attachSigil`）。定義（コスト・効果）は `data/crystallography/sigil/*.json` を `SigilReloader` が読み込み `SigilRegistry` に登録するデータ駆動方式。プレイヤー向けの効果一覧・実装状況（✅/⚠️/❌）は [Crystals#シジル](Crystals#シジル) を参照。

付与コストは結晶の `carat` から消費される（`SigilRegistry.Definition#cost`、既存付与分の合計 + 新規コスト が carat 以下でないと付与不可）。実際の効果は種類によって適用箇所が異なる：

- **無条件加算**（剛力の攻撃力+3等）：`CrystalToolLogic#buildStats` の結晶合計計算に `sigilAtkBonus` として合算
- **条件付き加算・命中時効果**（浄化＝アンデッド特攻、凍結＝鈍化付与等）：ダメージ確定前の `LivingIncomingDamageEvent` を購読する `SigilCombatHooks` でのみ正しく実装できる（`hurtEnemy` は既にダメージ確定後のフックのため間に合わない）
- **本物の vanilla エンチャント付与**（招雷・忠誠・無限・重撃・突進等、vanilla 側アイテムクラスが内部でエンチャント成分を直接見て挙動を切り替える「能力ゲート」系）：`CrystalToolLogic#applyGrantedEnchantments` が結晶に付与された全シジルの `grants` をフォーム一致で集計し、レベルは同一エンチャントなら最大値を採用して `DataComponents.ENCHANTMENTS` へ丸ごと反映する。この mod のツールは vanilla のエンチャント台に対応していない（enchantable 未設定）ため、プレイヤーが独自に付けた本物のエンチャントとの衝突は起こらず、常に総入れ替えでよい
- **アミュレット（防具）への vanilla エンチャント付与**（火炎耐性・氷渡り・飛び道具耐性・刺の鎧・水中採掘・ダメージ軽減・スニーク速度上昇）：`SigilRegistry.Definition#armorGrants`（`ArmorGrant(Optional<EquipmentSlot> slot, enchantment, level)`。`slot` が空なら防具4部位のどこに付与されていても発動）を `AmuletStatLogic#applyGrantedEnchantments` が集計し、ツール版と同じ仕組みで `DATA_COMPONENTS.ENCHANTMENTS` に反映する。呼び出しは `AmuletStatLogic#applyComputedStats` の末尾（結晶構成が変わるたびに再計算される既存の経路）から行うため、ツール側のような `ServerRegistryHolder` 経由の静的アクセスは不要（`applyComputedStats` が受け取る `HolderLookup.Provider` をそのまま使える）
- **対応する vanilla エンチャントが存在しない常時効果**（水棲の水中呼吸）：`SigilRegistry.Definition#wornEffect`/`wornEffectSlot`/`wornEffectAmplifier` として持たせ、`AmuletStatLogic#applyWornEffects` を毎tick（`CrystalTraitTickHooks` から4部位ぶん）呼び出して、残り時間が一定以下になったら再付与するポーション効果として実現している
- **バニラのマルチショット/無限は「弓専用」「クロスボウ専用」ではなかった**：`Enchantments.MULTISHOT`/`INFINITY` はどちらも `ItemTags.XXX_ENCHANTABLE` によるエンチャント**台**での適用制限があるだけで、実際の効果（`EnchantmentEffectComponents.PROJECTILE_COUNT`/`PROJECTILE_SPREAD`/`AMMO_USE`）は `BowItem`/`CrossbowItem` 共通の親クラス `ProjectileWeaponItem#draw`/`useAmmo` から汎用的に読まれる。テーブル経由のエンチャントではなく `DataComponents.ENCHANTMENTS` を直接書き換えるこの mod では台の制限は関係ないため、無限をクロスボウにも、マルチショットを弓にも問題なく付与できる。さらに `PROJECTILE_COUNT` はレベル比例（`AddValue(perLevel(2.0F))`、基本1本+レベル×2本）なので、vanilla では到達できない Lv2（矢5本）を直接付与するだけで実現できる（弓/クロスボウの `Flame` も同じ `PROJECTILE_SPAWNED` 系の汎用効果だが、こちらは `Ignite(constant(100.0F))` と着火秒数が固定でレベルに依存しないため、Lv2相当は別途カスタム実装が必要——下記参照）
- **火炎シジルの弓/クロスボウ「Lv2」**：vanilla の Flame エンチャントは着火時間が固定100tickでレベルに関わらず変化しないため、レベルを上げても「延焼時間を延ばす」効果は得られない。そこで `CrystalTraitFireHooks`（blazing トレイトの延焼延長と同じ仕組み・同じ保留倍率アタッチメントを共用）に、フォームがBOW/CROSSBOWかつ結晶に flame シジルが付与されている場合の2倍延長を追加した
- **蒼炎（wisp）のソウルフレイム**：`SigilRegistry.Definition#soulFlameIgniteSeconds` を持たせ、`SigilCombatHooks` の命中判定内で対象を着火（`igniteForSeconds`）しつつ `AttachmentTypeRegistry.SOUL_FIRE_IGNITED` を直接 true にする。以降の見た目（青い炎）・継続燃焼2倍ダメージは既存の `SoulFireIgnitionHooks` がブロック起源判定と同じ経路でそのまま処理する（着火元がブロックか武器かを区別しない設計だったため、素直に流用できた）
- **加速（haste）弓の引き絞り速度**：vanilla に「引き絞り速度」を変えるエンチャント効果コンポーネントは無く、`BowItem#getPowerForTime` は static かつ `releaseUsing` 内で直接呼ばれる非分解の実装のため、`CrystalBow#releaseUsing` を丸ごとポートし、`timeHeld`（引き絞り経過tick）を haste シジルの付与数（=結晶1個につき+15%）に応じて水増ししてから `getPowerForTime` に渡す方式にした
- **修繕（mending）**：この mod の耐久値は `ToolLoadout#currentDurability` でロードアウト単位に独自管理しており、`CrystalToolLogic#applyComputedStats` が呼ばれるたびに `stats.durability() - currentDurability` から `DataComponents.DAMAGE` を再計算・上書きしてしまう。一方バニラの Mending は経験値玉取得時（`ExperienceOrb#repairPlayerItems`）に `ItemStack#setDamageValue` で DAMAGE を直接減らすだけで、この mod の耐久管理を一切経由しない。何もしなければ次回の `applyComputedStats` でその場で元通りに上書きされ、修繕が機能しないように見えてしまう。
  - 対策として `applyComputedStats` の冒頭に `reconcileExternalDamageChange` を追加：現在の DAMAGE が「currentDurability から計算される期待値」より減っていたら、その差分を「外部から回復された分」とみなし `updateActiveCurrentDurability` で currentDurability 側に反映してから通常の処理に進む。これにより「DAMAGE を直接書き換える系の外部要因」全般（今のところ Mending のみ）を、追加のイベントフックを増やさずに素の vanilla エンチャント付与（`grants`）だけで機能させられる。
  - `PlayerXpEvent.PickupXp` を使って経験値玉取得自体を横取りする案も検討したが、この方式だと `ExperienceOrb` 側の非公開フィールド（`count`/`discard()`等）を伴う消費処理まるごと再実装が必要になり、割に合わないため採用しなかった。
  - バニラの Mending エンチャント自体は常にレベル1固定（マイナー引きがない）。設計docの「修繕(2)」＝「同じ経験値でより多くの耐久値を回復できる」という趣旨は、本体エンチャントのレベルではなく NeoForge が公開している `IItemExtension#getXpRepairRatio(ItemStack)`（経験値→耐久回復の変換比率、デフォルト1.0=0.5経験値につき耐久1回復）で表現した：`CrystalToolLogic#getXpRepairRatio` が `stack` の `DataComponents.ENCHANTMENTS` に本物の Mending が含まれていれば比率を2倍にして返す。この判定は `applyGrantedEnchantments` が既に反映済みの結果を見るだけで、結晶インベントリを読み直す必要が無い（`getXpRepairRatio(ItemStack)` はそもそも `RegistryAccess` を受け取れないためこの方が都合が良い）。14種類のフォーム別Itemクラス全てと `ToolBase` に、他の共通ロジックと同じ1行委譲のoverrideとして追加している。

## アミュレット（防具）

頭/胴/脚/足の4部位からなる防具。`ToolBase` 系とは独立した `AmuletItem implements IAmuletItem`（素の `Item`、`DataComponents.EQUIPPABLE` で防具スロットを指定。`ArmorItem` は継承していない）。プレイヤー向けの機能概要は [Amulets](Amulets) を参照。

### レンダリング

各部位のモデル（`AmuletHeadModel` 等、BlockBench エクスポートを手動移植）は、頭/胴/胴/右足にそれぞれ追従する（脚は胴、足は右足。足は左足側にも結晶を伴わない装飾鎖を持つ）。3個の結晶ソケットをそれぞれ独立した色で塗り分ける必要があるが、ここで2つの罠を踏んだ：

1. **モデルインスタンスの使い回し不可**：同一モデルインスタンスの `visible` を切り替えながら複数回 `submitModel` すると、`submitModel` は描画を遅延させるだけで `visible` は後段の描画時に読まれるため、全ての遅延描画が「最後に設定した状態」で描画されてしまう。→ 部位ごとに **3個の専用モデルインスタンス**（各インスタンスは特定の結晶スロットのキューブだけ `visible=true` に固定）を一度だけ作って使い回す方式に変更。
2. **`RenderLivingEvent.Post` は姿勢が巻き戻された後に発火する**：`LivingEntityRenderer#submit` は `poseStack.popPose()` した後に `RenderLivingEvent.Post` を発火するため、ここで読める `poseStack` は体の回転（`setupRotations`）が既に巻き戻されており、結晶の位置・向きがおかしくなる（通常の防具レイヤーはこの pop より前、レイヤーリストのループ内で描画されるため正しく動く）。→ `RenderLivingEvent.Post` を使うのをやめ、`EntityRenderersEvent.AddLayers` で `RenderLayer` （`AmuletCrystalLayer`）を防具レイヤーと同じリストに登録することで解決した。

インベントリアイコンの着色は、ツール側の `CrystalTintSource` パターン（`item/<name>.json` の `tints` 配列 + レイヤー別テクスチャ）をそのまま流用した `AmuletCrystalTintSource` で実現している。

### 装備効果

`AmuletStatLogic`（`CrystalToolLogic` の防具版）が、宝飾台で結晶構成が変わるたびに防御力/靭性/ノックバック耐性/移動速度を再計算し `DataComponents.ATTRIBUTE_MODIFIERS` に反映する。計算式は [Amulets](Amulets#装備効果) を参照。ツール側と違い、単一属性を2つのmodifierに分けて表示するような特殊なツールチップ処理は不要（vanilla標準の装備ツールチップ表示がそのまま正しく機能する）。

### JewelryTable 側の対応

アミュレットには form/loadout/reconcile の概念が無いため、`ICrystalTool` 用の複雑なリング構成をバイパスする専用の `UiState.AMULET` を追加した。CENTER（防具本体）と CRYSTALS（3枠）のみを INTERACTIVE 表示し、`ToolInventory` への読み書きだけを行う。

## JewelryTable の REGISTRIES 管理機能

初期状態で登録済みの REGISTRIES 枠を選択すると、その内容（フォーム＋結晶）を編集モードへ読み込める。編集中は：

- **Space** キーでその枠の登録を削除
- 別の REGISTRIES 枠を選択すると、2つの枠の登録内容をスワップ（並べ替え）
- **Esc** キーで編集をキャンセル（登録内容には触れない）

## ソウルファイア着火システム

蒼炎(wisp)シジルの着想元として、「ソウルファイアに着火されたmobは青い炎で燃え、燃焼ダメージが増える」というバニラのソウルファイアブロック自体の性質（接触ダメージが通常の炎の2倍）を、燃焼中ずっと続くように拡張したベースシステム。シジルの付与状態とは独立に、mob（プレイヤー含む）が実際にソウルファイアで着火された場合は常にこの挙動になる。

- **着火元の判定**：バニラは「何に着火されたか」を内部で区別しない（通常の炎もソウルファイアも `BaseFireBlock.fireIgnite` という同じ経路を通る）ため、毎tick足元のブロックを見て判定するヒューリスティックを採用（`SoulFireIgnitionHooks`）。足元が `minecraft:soul_fire` ならソウルファイア起源、`minecraft:fire` なら通常起源とみなして都度上書きし、判定結果は同期対象のエンティティアタッチメント（`SOUL_FIRE_IGNITED`）に保持する。炎から離れて燃え続けている間は直前の判定を維持し、鎮火したら解除する。
- **燃焼ダメージ2倍**：`LivingIncomingDamageEvent` で `minecraft:on_fire` ダメージを検知し、`SOUL_FIRE_IGNITED` が立っていればダメージを2倍にする（バニラのソウルファイアブロックの接触ダメージが通常の2倍[2.0 vs 1.0]であることに倣った数値）。
- **mob本体の炎の見た目**：バニラの炎エフェクト（`FlameFeatureRenderer`）はテクスチャ選択が完全にハードコードされておりMixin無しでは差し替えられないため、次の2段構えで実現している（`SoulFireFlameRenderer`）。
  1. NeoForgeの `RegisterRenderStateModifiersEvent` でエンティティのレンダー状態にフラグを焼き込み、該当エンティティのバニラ炎表示を無効化する。
  2. `RenderLivingEvent.Post`（バニラの炎提出より前に発火する）で、`FlameFeatureRenderer` と同じ頂点計算をバニラのソウルファイア(ブロック用)テクスチャ（`soul_fire_0`/`1.png`）を使って再現し提出する。これらのテクスチャは16×512(16×16フレームが32枚)のアトラス用アニメシートだが、アトラスを経由しない単体テクスチャとして貼っているため、ワールドのtick数を使って自前でフレームを切り替えることで元のアニメーションを再現している。
- **一人称視点の炎オーバーレイ**：こちらはNeoForgeが用意している `RenderBlockScreenEffectEvent`（キャンセル可能）で素直に差し替えられる。プレイヤー自身が対象の場合はバニラの描画をキャンセルし、`minecraft:block/soul_fire_1` をブロックアトラス経由（`SpriteGetter`）で取得して描画する。こちらはアトラス自身のティック機構がそのまま効くため、mob側と違って自前のフレーム切り替えは不要。

## 固有アビリティ (traits) の Lv システムと個別実装メモ

`CrystalTraitLogic` が全トレイトの共通ロジック（Lv計算・vanillaエンチャント付与の集計）を持ち、実際の適用は用途別のフッククラス（`CrystalTraitCombatHooks`/`CrystalTraitFireHooks`/`CrystalTraitMiningHooks`/`CrystalTraitTickHooks`/`CrystalTraitProjectileHooks`）に分かれている。プレイヤー向けの一覧は [Crystals#固有アビリティ-traits](Crystals) を参照。

### Lv（複数積んだときの重ね掛け）の2種類の数え方

- **個数ベース**（`CrystalTraitLogic#countTrait`/`traitLevel`）：そのトレイトを持つ結晶の枚数をそのまま `maxLevel` でクランプ。効果範囲拡張（resonance/freezing/magnetism）・効果時間延長（blazing/levitation/wither）・補正強化（diamond/breezing/conduction/lifesteal/amplify）の3グループは `SCALING_MAX_LEVEL=3`、それ以外は `DEFAULT_MAX_LEVEL=1`（複数積んでも変化しない）。
- **種類ベース**（`CrystalTraitLogic#distinctCrystalTypesWithTrait`）：golden/fools_gold専用の特例で、そのトレイトを持つ「異なる結晶アイテム」の種類数を見る（`Set<Item>` で重複除去）。同じ結晶を2〜3個積んでも上がらないが、対応する2種類（金+ブルートゴールド、黄鉄鉱+黄銅鉱）を組み合わせるとLv2になる。この理由で、両者は結晶側stats JSONで別々のtraits文字列（`golden`と`fools_gold`）を使い、`mergeLoadoutEnchantGrants`側では同じ幸運/ドロップ増加ロジックを個別に呼んで`Math.max`で合流させている。

### resonance（連鎖採掘）

`CrystalTraitMiningHooks#onBlockDrops`（`BlockDropsEvent`）内で、フォームごとの対象カテゴリ（ピッケル＝8種の鉱石タグOR、斧＝`BlockTags.LOGS`、シャベル/クワ＝`MINEABLE_WITH_SHOVEL`/`MINEABLE_WITH_HOE`）に一致するブロックを採掘したときだけ、半径 `Lv×1` ブロック以内の同カテゴリブロックを連鎖破壊する。

- vanillaの `Level#destroyBlock` は内部で `Block.dropResources(..., ItemStack.EMPTY)` を呼ぶため、実際に使用中の道具（幸運等のエンチャント判定に必要）を渡せない。そこで同等の処理（`levelEvent`→`dropResources`→`removeBlock`→`gameEvent`）を道具付きで自前に組んだ `mineBonusBlock` を用意し、耐久消費も `tool.hurtAndBreak` で明示的に行っている（この mod の耐久値は `damageItem` が常に0を返して独自管理する仕組みのため、この経路を通しても正しく処理される）。
- 連鎖破壊した先でも `Block.dropResources` は同じ `BlockDropsEvent` を発火するため、`onBlockDrops` が再帰的に呼ばれる。無限連鎖を防ぐため `ThreadLocal<Boolean>` の展開中フラグ（`RESONANCE_EXPANDING`）で二重展開だけを止めている（1回破壊するごとの半径探索そのものは許可するので、smelting/freezingは連鎖採掘したブロックにも正しく適用される）。

### ender（旧 swap）

`ProjectileImpactEvent` を購読し、着弾時の `HitResult` がブロックなら射手をエンダーパール同様にテレポート、エンティティ（`LivingEntity`）なら射手とターゲットの位置を入れ替える（`CrystalTraitProjectileHooks`）。矢等の `Projectile` はどの武器から発射されたかを保持しないため、着弾時点での射手のメイン/オフハンドの持ち物を見て判定する近似（射手が発射後に武器を持ち替えた場合はズレる）。テレポート自体は `Entity#teleportTo(x,y,z)` という同一ディメンション内限定の単純な再配置APIを使い、`ThrownEnderpearl` のような次元またぎ・ポータルクールダウン等の処理は行っていない。

### sonic の弓挙動

`CrystalBow#releaseUsing` は vanilla `BowItem` の実装を丸ごとポートしており（haste シジルの引き絞り速度補正のため既にそうなっていた）、sonicトレイトがあれば `timeHeld` を半分にして計算前チャージを2倍相当にし、`draw()` で矢を消費した上で通常の `shoot()` の代わりに `Warden` の `SonicBoom` ビヘイビア（ダメージ10・ノックバック計算式）を移植した `fireSonicBoom` を呼ぶ。着弾判定は `ProjectileUtil.getHitResultOnViewVector` でプレイヤーの視線方向をレイキャストする。

### turtle のツール/防具にまたがる実装

- ツール（採掘速度）：`aquatic` トレイトの速度ボーナス（×1.5の超過分）を、同ロードアウトに `turtle` があれば2倍にする（`CrystalTraitMiningHooks#onBreakSpeed`）。
- アミュレット ヘルメット：`Player#turtleHelmetTick` は `Items.TURTLE_HELMET` への同一性チェックで固定されオーバーライドできないため、`AmuletStatLogic#applyWornEffects` に同じ効果（`WATER_BREATHING`, duration=200, amplifier=0, ambient/visible=false）を独自に再現する分岐を追加した。
- アミュレット ブーツ：`AmuletStatLogic#applyGrantedEnchantments` に、FEETスロットで turtle トレイトを検出したら本物の `DEPTH_STRIDER` Lv1を合流させる分岐を追加（シジル由来の `armor_grants` と同じマップに `Math.max` で合流）。

### levitation のブーツ効果

NeoForgeの `IItemExtension#canWalkOnPowderedSnow(ItemStack, LivingEntity)`（デフォルトは `stack.is(Items.LEATHER_BOOTS)` の判定そのもの＝革の靴が粉雪に沈まない仕組み）を `AmuletItem` でオーバーライドし、FEETスロットで levitation トレイトを検出したら true を返すだけで実現している。専用のタグやイベントは不要。

### levitation の空中採掘ペナルティ無効化

`Player#getDestroySpeed` は、`PlayerEvent.BreakSpeed` を発火する直前に `if (!this.onGround()) speed /= 5.0F;` という固定ペナルティを掛けている（ジャンプ中や落下中の採掘を遅くする仕様）。`CrystalTraitMiningHooks#onBreakSpeed` はこのイベントを購読しているため、既にこの除算が適用された後の値しか見えない。levitation トレイトがあり、かつ `!player.onGround()` のときは、単純にその逆数（×5.0）を掛け戻すことでこのペナルティだけを打ち消している（他の倍率・減速要因はそのまま残る）。

## 既知の制限・未実装の機能

- スパナ（ブロック回転）フォームは未実装
- 結晶化槽・液晶・結晶ランタンは構想段階で、コードは一切存在しない
- 強化システム（使用に応じて性能が min → max へ伸びる仕組み）は設計のみで未実装
- カテゴリごとのセット効果（[Crystals](Crystals) 参照）は未実装。`category` は現状 `raw_ore` 判定にしか使われていない。traits（固有アビリティ）は `CrystalTraitLogic` 以下で実装済み（[Crystals#固有アビリティ-traits](Crystals) 参照）。かつて未実装だった resonance（連鎖採掘）/swap→ender（テレポート・位置入れ替え）も実装済み
- UIでのツール切り替え手段は「ホットキー＋ホイールスクロール」のみ実装済み。ラジアルメニュー展開や、注視ブロックに応じた自動切り替えは未実装
- アミュレット（防具）にサバイバル用のクラフトレシピが無く、現状クリエイティブタブからしか入手できない
- 剣の薙ぎ払い（sweep）攻撃自体はバニラの `canPerformAction` 経路で既に動作しているが、設計doc上の「短剣＋剣の連撃」はKNIFEフォームがハサミ(`CrystalShears`)に置き換わったため実質的に構想が消滅しており、未実装のまま