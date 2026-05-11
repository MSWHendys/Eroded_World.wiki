# Crafting & Quality Config

File:

```text
config/ErodedWorld/crafting.json
```

---

## Global

| Setting | Default | Meaning |
|---|---:|---|
| `enabled` | `true` | Enables the crafting overhaul. |

---

## Crafting energy

| Setting | Default | Meaning |
|---|---:|---|
| `energy.enabled` | `true` | Enables energy consumption when crafting. |
| `energy.woodCraftCost` | `1` | Base cost for recipes using wooden materials. |
| `energy.stoneCraftCost` | `2` | Base cost for recipes using stone materials. |
| `energy.ironCraftCost` | `3` | Base cost for recipes using iron materials. |
| `energy.diamondCraftCost` | `4` | Base cost for recipes using diamond materials. |
| `energy.netheriteCraftCost` | `5` | Base cost for recipes using netherite materials. |
| `energy.minorCraftCost` | `0` | Base cost for uncategorized or minor items. |
| `energy.minimumCraftCost` | `1` | Minimum final energy cost after all multipliers. |
| `energy.simpleRecipeEnergyMultiplier` | `0.80` | Energy multiplier for simple recipes. |
| `energy.normalRecipeEnergyMultiplier` | `1.00` | Energy multiplier for normal recipes. |
| `energy.complexRecipeEnergyMultiplier` | `1.30` | Energy multiplier for complex recipes. |
| `energy.poorQualityEnergyMultiplier` | `1.10` | Energy multiplier if the predicted result quality is Poor. |
| `energy.standardQualityEnergyMultiplier` | `1.00` | Energy multiplier if the predicted result quality is Standard. |
| `energy.excellentQualityEnergyMultiplier` | `0.90` | Energy multiplier if the predicted result quality is Excellent. |


---

## CG gain

| Setting | Default | Meaning |
|---|---:|---|
| `cg.enabled` | `true` | Enables or disables CG gain from crafting. |
| `cg.baseCgDamageable` | `0.6` | Base CG gain for damageable items such as tools, weapons, and armor. |
| `cg.baseCgGeneric` | `0.1` | Base CG gain for generic non-damageable crafted items. |
| `cg.simpleRecipeCgMultiplier` | `0.75` | CG multiplier for simple recipes. |
| `cg.normalRecipeCgMultiplier` | `1.00` | CG multiplier for normal recipes. |
| `cg.complexRecipeCgMultiplier` | `1.25` | CG multiplier for complex recipes. |

---

## Quality

| Setting | Default | Meaning |
|---|---:|---|
| `quality.enabled` | `true` | Enables or disables item quality application. |
| `quality.qualityPoorToStandard` | `40.0` | Score required to craft Standard quality instead of Poor. |
| `quality.qualityStandardToExcellent` | `120.0` | Score required to craft Excellent quality. |
| `quality.inputQualityInfluence` | `15.0` | Determines how strongly input item quality affects the final result. |
| `quality.poorInputBlockExcellentBelow` | `0.5` | Prevents Excellent quality if average input quality is below this value. |
| `quality.poorDurabilityMultiplier` | `0.65` | Max durability multiplier for Poor quality items. |
| `quality.standardDurabilityMultiplier` | `1.0` | Max durability multiplier for Standard quality items. |
| `quality.excellentDurabilityMultiplier` | `1.4` | Max durability multiplier for Excellent quality items. |
| `quality.poorRepairMultiplier` | `0.80` | Repair efficiency multiplier for Poor quality items. |
| `quality.standardRepairMultiplier` | `1.0` | Repair efficiency multiplier for Standard quality items. |
| `quality.excellentRepairMultiplier` | `1.15` | Repair efficiency multiplier for Excellent quality items. |

