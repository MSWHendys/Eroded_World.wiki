# crafting.json

File:

```text
config/ErodedWorld/crafting.json
```

---

## Global

| Setting | Default | Meaning |
|---|---:|---|
| `enabled` | `true` | Enables or disables the entire Crafting system. |

---

## Energy

| Setting | Default | Meaning |
|---|---:|---|
| `energy.enabled` | `true` | Enables or disables energy costs for crafting. |
| `energy.minimumCraftCost` | `1` | Minimum energy cost applied to crafting actions. |
| `energy.minorCraftCost` | `0` | Energy cost used for minor or very simple crafting actions. |
| `energy.woodCraftCost` | `1` | Base energy cost for wood-tier crafting. |
| `energy.stoneCraftCost` | `2` | Base energy cost for stone-tier crafting. |
| `energy.ironCraftCost` | `3` | Base energy cost for iron-tier crafting. |
| `energy.diamondCraftCost` | `4` | Base energy cost for diamond-tier crafting. |
| `energy.netheriteCraftCost` | `5` | Base energy cost for netherite-tier crafting. |
| `energy.simpleRecipeEnergyMultiplier` | `0.80` | Energy multiplier applied to simple recipes. |
| `energy.normalRecipeEnergyMultiplier` | `1.00` | Energy multiplier applied to normal recipes. |
| `energy.complexRecipeEnergyMultiplier` | `1.30` | Energy multiplier applied to complex recipes. |
| `energy.poorQualityEnergyMultiplier` | `1.10` | Energy multiplier applied when crafting poor-quality items. |
| `energy.standardQualityEnergyMultiplier` | `1.00` | Energy multiplier applied when crafting standard-quality items. |
| `energy.excellentQualityEnergyMultiplier` | `0.90` | Energy multiplier applied when crafting excellent-quality items. |

---

## Quality

| Setting | Default | Meaning |
|---|---:|---|
| `quality.enabled` | `true` | Enables or disables the item quality system for crafting. |
| `quality.qualityPoorToStandard` | `40.0` | Threshold where crafted item quality improves from poor to standard. |
| `quality.qualityStandardToExcellent` | `120.0` | Threshold where crafted item quality improves from standard to excellent. |
| `quality.inputQualityInfluence` | `15.0` | Controls how strongly input item quality affects the crafted result. |
| `quality.poorInputBlockExcellentBelow` | `0.5` | Prevents excellent results when input quality is too poor. |
| `quality.poorDurabilityMultiplier` | `0.65` | Durability multiplier applied to poor-quality items. |
| `quality.standardDurabilityMultiplier` | `1.0` | Durability multiplier applied to standard-quality items. |
| `quality.excellentDurabilityMultiplier` | `1.4` | Durability multiplier applied to excellent-quality items. |
| `quality.poorRepairMultiplier` | `0.80` | Repair effectiveness multiplier for poor-quality items. |
| `quality.standardRepairMultiplier` | `1.0` | Repair effectiveness multiplier for standard-quality items. |
| `quality.excellentRepairMultiplier` | `1.15` | Repair effectiveness multiplier for excellent-quality items. |

---

## CG

| Setting | Default | Meaning |
|---|---:|---|
| `cg.enabled` | `true` | Enables or disables the crafting CG calculation system. |
| `cg.baseCgDamageable` | `0.6` | Base CG value used for damageable items. |
| `cg.baseCgGeneric` | `0.1` | Base CG value used for generic non-damageable items. |
| `cg.simpleRecipeCgMultiplier` | `0.75` | CG multiplier applied to simple recipes. |
| `cg.normalRecipeCgMultiplier` | `1.00` | CG multiplier applied to normal recipes. |
| `cg.complexRecipeCgMultiplier` | `1.25` | CG multiplier applied to complex recipes. |