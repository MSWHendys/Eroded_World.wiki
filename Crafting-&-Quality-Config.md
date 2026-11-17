# Crafting & Quality Config — Eroded World 1.1.1

Configuration file: `config/ErodedWorld/crafting.json`  
**Applicable builds:** Minecraft 1.21.6–1.21.11 and 26.1–26.4-snapshot-3.  
**Verification:** Defaults and field names checked against the compiled `CraftingConfig` classes in the 1.21.11 JAR; both version families were compared in the static 1.1.1 audit. This does not replace runtime testing.

> [!IMPORTANT]
> **Version 1.1.1 changed equipment Quality progression.** Woodworking/Smelting CG and Material Mastery are both active, but **Material Mastery determines crafted equipment Quality**. The older config fields `qualityPoorToStandard`, `qualityStandardToExcellent` and `poorRepairMultiplier` are **not** fields in the current `CraftingConfig.Quality` class. Do not copy them from legacy Wiki examples.

## 1. Complete default crafting.json

```json
{
  "enabled": true,
  "energy": {
    "enabled": true,
    "minimumCraftCost": 1,
    "minorCraftCost": 0,
    "woodCraftCost": 1,
    "stoneCraftCost": 2,
    "ironCraftCost": 3,
    "diamondCraftCost": 4,
    "netheriteCraftCost": 5,
    "loomEnergyCost": 1,
    "grindstoneEnergyCost": 1,
    "cartographyEnergyCost": 1,
    "stonecutterHardnessMultiplier": 1.0,
    "stonecutterMinEnergyCost": 1,
    "stonecutterMaxEnergyCost": 4,
    "simpleRecipeEnergyMultiplier": 0.8,
    "normalRecipeEnergyMultiplier": 1.0,
    "complexRecipeEnergyMultiplier": 1.3,
    "poorQualityEnergyMultiplier": 1.1,
    "standardQualityEnergyMultiplier": 1.0,
    "excellentQualityEnergyMultiplier": 0.9
  },
  "quality": {
    "enabled": true,
    "inputQualityInfluence": 15.0,
    "poorInputBlockExcellentBelow": 0.5,
    "poorDurabilityMultiplier": 0.65,
    "standardDurabilityMultiplier": 1.0,
    "excellentDurabilityMultiplier": 1.4,
    "standardRepairMultiplier": 1.0,
    "excellentRepairMultiplier": 1.15,
    "materialMastery": {
      "maxMastery": 100.0,
      "poorToStandard": 20.0,
      "standardToExcellent": 60.0,
      "simpleRecipeGainMultiplier": 0.75,
      "normalRecipeGainMultiplier": 1.0,
      "complexRecipeGainMultiplier": 1.25,
      "woodGainMultiplier": 4.0,
      "leatherGainMultiplier": 3.5,
      "stoneGainMultiplier": 3.0,
      "goldGainMultiplier": 2.75,
      "ironGainMultiplier": 2.25,
      "diamondGainMultiplier": 1.75,
      "netheriteGainMultiplier": 1.25,
      "otherGainMultiplier": 1.0,
      "netheritePreserveStandardAt": 30.0,
      "netheritePreserveExcellentAt": 75.0
    }
  },
  "cg": {
    "enabled": true,
    "baseCgDamageable": 0.6,
    "baseCgGeneric": 0.1,
    "simpleRecipeCgMultiplier": 0.75,
    "normalRecipeCgMultiplier": 1.0,
    "complexRecipeCgMultiplier": 1.25
  }
}
```

The structure has four top-level entries: `enabled`, `energy`, `quality`, and `cg`. Material Mastery is nested under `quality.materialMastery`.

## 2. Global switch

| Key | Default | Purpose |
|---|---:|---|
| `enabled` | `true` | Enables Eroded World crafting integrations. |

The current configuration uses native JSON. Follow the [[Configuration Guide]] for validation and reload instructions.

## 3. Crafting and workstation Energy

### General material costs

| Key (`energy.*`) | Default | Description |
|---|---:|---|
| `enabled` | `true` | Enable Eroded crafting-related Energy costs. |
| `minimumCraftCost` | `1` | Minimum normal crafting cost. |
| `minorCraftCost` | `0` | Unknown/other material. |
| `woodCraftCost` | `1` | Wood tier. |
| `stoneCraftCost` | `2` | Stone tier. |
| `ironCraftCost` | `3` | Iron tier. |
| `diamondCraftCost` | `4` | Diamond tier. |
| `netheriteCraftCost` | `5` | Netherite tier. |

Normal crafting uses the **highest recognized input material cost**, not the sum of input costs. Gold and copper are not separate Energy-cost tiers in this configuration.

### Recipe and Quality Energy multipliers

| Key (`energy.*`) | Default |
|---|---:|
| `simpleRecipeEnergyMultiplier` | `0.80` |
| `normalRecipeEnergyMultiplier` | `1.00` |
| `complexRecipeEnergyMultiplier` | `1.30` |
| `poorQualityEnergyMultiplier` | `1.10` |
| `standardQualityEnergyMultiplier` | `1.00` |
| `excellentQualityEnergyMultiplier` | `0.90` |

```text
Approximate Crafting Table Energy cost =
    highest input material cost
    × recipe-difficulty Energy multiplier
    × predicted equipment-Quality Energy multiplier
```

The implementation rounds the result and applies the configured minimum. The Quality prediction in 1.1.1 is related to **Material Mastery**, not the sum of CG skills.

### Additional workstations

| Key (`energy.*`) | Default |
|---|---:|
| `loomEnergyCost` | `1` |
| `grindstoneEnergyCost` | `1` |
| `cartographyEnergyCost` | `1` |
| `stonecutterHardnessMultiplier` | `1.0` |
| `stonecutterMinEnergyCost` | `1` |
| `stonecutterMaxEnergyCost` | `4` |

Stonecutter Energy depends on the output block hardness and is bounded by the configured min/max.

Anvil and Smithing Table also have Energy integrations. Their costs use material/Quality factors and are scaled using relevant Energy settings in `energy.json` (including `energyPerSegment`).

## 4. Equipment Quality

| Key (`quality.*`) | Default | Description |
|---|---:|---|
| `enabled` | `true` | Enables Eroded equipment Quality integration. |
| `inputQualityInfluence` | `15` | Input Quality affects score by up to ±15 on the normal 0–2 scale. |
| `poorInputBlockExcellentBelow` | `0.5` | Average input Quality below this value prevents Excellent. |
| `poorDurabilityMultiplier` | `0.65` | Poor max durability multiplier. |
| `standardDurabilityMultiplier` | `1.0` | Standard max durability multiplier. |
| `excellentDurabilityMultiplier` | `1.4` | Excellent max durability multiplier. |
| `standardRepairMultiplier` | `1.0` | Normal repair amount for Standard. |
| `excellentRepairMultiplier` | `1.15` | Repair amount for Excellent. |

**Removed/obsolete in 1.1.1:** `quality.qualityPoorToStandard`, `quality.qualityStandardToExcellent`, and `quality.poorRepairMultiplier`. They are not part of the compiled current config model.

### How the input Quality average works

Only ingredients carrying an **explicit Eroded Quality component** participate in the input average. Poor = `0`, Standard = `1`, Excellent = `2`. If none do, the average is neutral (`1.0`). Ordinary ingredients do **not** dilute the average. This is verified against the compiled `InputQualityResolver.resolveAverage` logic.

```text
Equipment Quality score =
    Mastery for the crafted item’s material
    + (Average explicit input Quality - 1.0) × inputQualityInfluence
```

## 5. Material Mastery — quality.materialMastery

### Progression and Quality thresholds

| Key (`quality.materialMastery.*`) | Default |
|---|---:|
| `maxMastery` | `100` |
| `poorToStandard` | `20` |
| `standardToExcellent` | `60` |
| `simpleRecipeGainMultiplier` | `0.75` |
| `normalRecipeGainMultiplier` | `1.0` |
| `complexRecipeGainMultiplier` | `1.25` |

Quality thresholds for the **effective score**:

| Effective score | Result |
|---|---|
| Below `20` | Poor |
| `20` to below `60` | Standard |
| `60` or higher | Excellent |

These are defaults and can be changed in `quality.materialMastery`. If `poorInputBlockExcellentBelow` is triggered, Excellent is capped to Standard.

### Material-specific gain multipliers

| Key (`quality.materialMastery.*`) | Default |
|---|---:|
| `woodGainMultiplier` | `4.0` |
| `leatherGainMultiplier` | `3.5` |
| `stoneGainMultiplier` | `3.0` |
| `goldGainMultiplier` | `2.75` |
| `ironGainMultiplier` | `2.25` |
| `diamondGainMultiplier` | `1.75` |
| `netheriteGainMultiplier` | `1.25` |
| `otherGainMultiplier` | `1.0` |

Each material progresses independently. Material Mastery is gained from supported equipment crafting and determines equipment Quality for that material.

### Diamond → Netherite quality preservation

| Key (`quality.materialMastery.*`) | Default |
|---|---:|
| `netheritePreserveStandardAt` | `30` |
| `netheritePreserveExcellentAt` | `75` |

On supported Diamond → Netherite upgrades: Poor remains Poor; Standard needs at least `30` Netherite Mastery to remain Standard; Excellent needs at least `75` Netherite Mastery to remain Excellent (otherwise it becomes Standard).

## 6. Original Crafting Growth (CG)

The legacy-named system is **still active** in 1.1.1. Woodworking and Smelting CG increase while crafting and affect the Energy restored from food. They are **not** summed to determine equipment Quality.

| Key (`cg.*`) | Default |
|---|---:|
| `enabled` | `true` |
| `baseCgDamageable` | `0.6` |
| `baseCgGeneric` | `0.1` |
| `simpleRecipeCgMultiplier` | `0.75` |
| `normalRecipeCgMultiplier` | `1.0` |
| `complexRecipeCgMultiplier` | `1.25` |

The old CG progression slows as the skill approaches its maximum. The normal default cap is 100 per skill. At 100 Woodworking and 100 Smelting CG, the corresponding food-Energy bonus can reach **25%** under the audited formula.

## 7. Anvil, Grindstone and Smithing

| Workstation | Current Quality behavior |
|---|---|
| Anvil | Eligible durability repairs reduce Quality one step: Excellent → Standard → Poor. Poor equipment cannot be repaired further. |
| Grindstone | Combined durability repairs can reduce Quality; non-repair operations can preserve it. |
| Smithing Table | Applies Energy and supported Diamond → Netherite Quality-preservation rules based on Netherite Mastery. |

The normal Crafting Table CG pipeline should not be assumed for every workstation. Refer to [[Crafting & Quality]] for gameplay details.

## 8. Safety and configuration notes

- Validate your JSON before reloading; keep backups before significant balance changes.
- The nested `quality.materialMastery` object must remain correctly structured.
- Avoid copying older 1.1.0 Quality examples into 1.1.1 configuration.
- Some Minecraft/Fabric versions may have specialized runtime behavior despite the common config defaults; test non-default values on your server.
- Legacy permissions and earlier releases are separate from the current configuration reference.

## Related pages

- [[Crafting & Quality]]
- [[Energy & Stamina]]
- [[Energy & Stamina Config]]
- [[Configuration Guide]]
- [[Special Items & Blocks]]

> [!NOTE]
> **Source of this reference:** Current compiled 1.1.1 configuration classes and crafting resolvers, statically inspected. This page documents defaults rather than guaranteeing the exact behavior of every gameplay action without an in-game test.
