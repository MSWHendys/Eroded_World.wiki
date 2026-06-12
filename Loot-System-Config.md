# loot.json

File:

```text
config/ErodedWorld/loot.json
```

---

## Global

| Setting | Default | Meaning |
|---|---:|---|
| `enabled` | `true` | Enables or disables the Eroded loot system. |
| `maxItemsPerChest` | `5` | Maximum number of Eroded loot entries that can be added to one chest. |
| `erodedLootChance` | `0.5` | Overall chance that Eroded loot will be added to a generated chest. |

---

## Loot entries

The `loot` list defines which items can appear in Eroded loot chests.

| Setting | Default | Meaning |
|---|---:|---|
| `loot[].item` | varies | Item identifier used by the loot entry. Example: `minecraft:bread` or `eroded:energy_drink`. |
| `loot[].maxStack` | varies | Maximum amount of this item that can appear from one loot entry. |
| `loot[].chance` | varies | Chance weight used when selecting this item. Higher values make the item more common. |
| `loot[].quality` | `false` | Determines whether the item can receive quality data, if supported by the loot entry structure. |

---

## Default loot categories

| Category | Examples | Meaning |
|---|---|---|
| Food | `minecraft:bread`, `minecraft:cooked_beef`, `minecraft:apple`, `minecraft:golden_apple` | Basic survival food and rare healing items. |
| Light | `minecraft:torch`, `minecraft:lantern`, `eroded:eroded_torch`, `eroded:eroded_lamp` | Light sources useful for surviving darkness. |
| Basic materials | `minecraft:stick`, `minecraft:string`, `minecraft:leather`, `minecraft:bone`, `minecraft:coal` | Common survival and crafting materials. |
| Wood | `minecraft:oak_planks`, `minecraft:spruce_planks`, `minecraft:birch_planks` | Basic building and crafting resources. |
| Tools | `minecraft:wooden_pickaxe`, `minecraft:stone_sword`, `minecraft:iron_axe` | Basic tools and weapons from different tiers. |
| Ranged items | `minecraft:bow`, `minecraft:crossbow`, `minecraft:arrow` | Ranged combat equipment. |
| Armor | `minecraft:leather_helmet`, `minecraft:iron_chestplate` | Basic armor pieces. |
| Valuables | `minecraft:iron_ingot`, `minecraft:gold_ingot`, `minecraft:diamond`, `minecraft:emerald` | Valuable crafting and trading resources. |
| Redstone and tech | `minecraft:redstone`, `minecraft:lapis_lazuli`, `minecraft:quartz` | Technical and enchanting-related resources. |
| Utility | `minecraft:bucket`, `minecraft:flint_and_steel`, `minecraft:fishing_rod`, `minecraft:shears` | Utility tools for survival. |
| Rare | `minecraft:enchanted_book`, `minecraft:name_tag`, `minecraft:saddle`, `minecraft:trial_key` | Rare or special loot items. |
| Eroded items | `eroded:territory_module`, `eroded:territory_anchor`, `eroded:energy_drink`, `eroded:adrenaline_shot` | Custom items from the Eroded World mod. |

---

## Eroded item defaults

| Item | Max stack | Chance | Meaning |
|---|---:|---:|---|
| `eroded:territory_module` | `1` | `0.05` | Rare module used by the territory claim system. |
| `eroded:territory_anchor` | `1` | `0.09` | Rare anchor block used to create player claims. |
| `eroded:energy_drink` | `1` | `1.0` | Energy recovery item. |
| `eroded:adrenaline_shot` | `1` | `0.1` | Temporary survival item that grants adrenaline protection. |
| `eroded:eroded_lamp` | `1` | `0.01` | Very rare special lamp item. |
| `eroded:eroded_torch` | `1` | `0.3` | Eroded Torch item used as a limited rechargeable light source. |

---

## Notes

- The `loot` list can be edited to add, remove, or rebalance chest rewards.
- Higher `chance` values make an item more likely to appear.
- `maxItemsPerChest` limits how many Eroded loot entries can be added to a single chest.
- `erodedLootChance` controls whether the Eroded loot system modifies a chest at all.
- The `ensureDefaultEntries()` method can add missing default Eroded items back into the config when the config is reloaded.

Server owners can tune the loot list to make survival more generous, more punishing, or more progression-focused.

---
> [!NOTE]
> The loot system is intended to reward exploration without making early progression too easy.  
> Lower values make loot rarer, while higher values make Eroded chests more rewarding.

---
> [!TIP]
> For a harder survival experience, lower `erodedLootChance`, reduce `maxItemsPerChest`, or decrease the `chance` values of strong loot entries.
