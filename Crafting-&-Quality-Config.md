# crafting.json

Configuration file:

```text
config/ErodedWorld/crafting.json
```

This file controls Eroded World's crafting progression systems:

- Crafting Energy cost
- Crafting Growth (CG)
- item Quality
- Quality durability modifiers
- Anvil repair behavior
- Smithing Energy cost

For gameplay behavior, see:

[[Crafting & Quality]]

---

# Global

Default:

```json
"enabled": true
```

| Setting | Default | Meaning |
|---|---:|---|
| `enabled` | `true` | Master switch for Eroded World's Crafting, CG, Quality, Anvil and Smithing integrations. |

When disabled, the current implementation bypasses Eroded World's custom crafting processing.

This includes:

- Crafting Table Energy cost
- Crafting CG gain
- new Quality application
- Anvil Quality restrictions and Energy cost
- Smithing Table Energy cost

Existing items that already carry Eroded Quality data are not automatically rewritten when the system is disabled.

---

# Energy

Default:

```json
"energy": {
  "enabled": true,
  "minimumCraftCost": 1,
  "minorCraftCost": 0,
  "woodCraftCost": 1,
  "stoneCraftCost": 2,
  "ironCraftCost": 3,
  "diamondCraftCost": 4,
  "netheriteCraftCost": 5,
  "simpleRecipeEnergyMultiplier": 0.80,
  "normalRecipeEnergyMultiplier": 1.00,
  "complexRecipeEnergyMultiplier": 1.30,
  "poorQualityEnergyMultiplier": 1.10,
  "standardQualityEnergyMultiplier": 1.00,
  "excellentQualityEnergyMultiplier": 0.90
}
```

---

## Energy Settings

| Setting | Default | Meaning |
|---|---:|---|
| `energy.enabled` | `true` | Enables Eroded crafting-related Energy costs. |
| `energy.minimumCraftCost` | `1` | Minimum Energy cost for normal Crafting Table operations and minimum segment cost for Anvil/Smithing. |
| `energy.minorCraftCost` | `0` | Base cost for inputs not recognized as Wood, Stone, Iron, Diamond or Netherite. |
| `energy.woodCraftCost` | `1` | Base cost for recognized Wood-tier inputs. |
| `energy.stoneCraftCost` | `2` | Base cost for recognized Stone-tier inputs. |
| `energy.ironCraftCost` | `3` | Base cost for recognized Iron-tier inputs. |
| `energy.diamondCraftCost` | `4` | Base cost for recognized Diamond-tier inputs. |
| `energy.netheriteCraftCost` | `5` | Base cost for recognized Netherite-tier inputs. |
| `energy.simpleRecipeEnergyMultiplier` | `0.80` | Energy multiplier for Simple outputs. |
| `energy.normalRecipeEnergyMultiplier` | `1.00` | Energy multiplier for Normal outputs. |
| `energy.complexRecipeEnergyMultiplier` | `1.30` | Energy multiplier for Complex outputs. |
| `energy.poorQualityEnergyMultiplier` | `1.10` | Energy multiplier for predicted Poor Quality. |
| `energy.standardQualityEnergyMultiplier` | `1.00` | Energy multiplier for predicted Standard Quality. |
| `energy.excellentQualityEnergyMultiplier` | `0.90` | Energy multiplier for predicted Excellent Quality. |

---

# Energy Master Switch Interaction

Crafting Energy is active only when both are enabled:

```text
energy.json → server.enabled
crafting.json → energy.enabled
```

Disabling only:

```json
"energy": {
  "enabled": false
}
```

leaves:

- CG gain
- Quality calculation
- Quality durability effects

available while removing Eroded crafting-related Energy costs.

---

# Material Cost Detection

Normal Crafting Table Energy uses the **highest recognized material tier among the recipe inputs**.

The costs are not added together for every ingredient.

Example:

```text
Wood + Iron + Stick
```

uses the Iron tier:

```text
3
```

not:

```text
1 + 3 + ...
```

---

## Recognized Netherite Tier

Examples include:

- Netherite Ingot
- Netherite Scrap
- Netherite Block
- items whose ID/string contains `netherite_`

Default:

```text
5 Energy base cost
```

---

## Recognized Diamond Tier

Examples include:

- Diamond
- Diamond Block
- items whose ID/string contains `diamond_`

Default:

```text
4 Energy base cost
```

---

## Recognized Iron Tier

Examples include:

- Iron Ingot
- Iron Nugget
- Iron Block
- items whose ID/string contains `iron_`

Default:

```text
3 Energy base cost
```

---

## Recognized Stone Tier

Examples include:

- items in `minecraft:stone_tool_materials`
- Cobblestone
- Stone
- items whose ID/string contains `stone_`

Default:

```text
2 Energy base cost
```

---

## Recognized Wood Tier

Examples include:

- items in `minecraft:planks`
- items in `minecraft:logs`
- items whose ID/string contains `wooden_`

Default:

```text
1 Energy base cost
```

---

# Minor Tier

Anything not recognized by the material resolver falls back to:

```text
minorCraftCost
```

Default:

```text
0
```

> [!IMPORTANT]
> The current Energy material resolver does **not** have separate Gold or Copper tiers.
>
> Gold and Copper outputs can still count toward **Smelting CG**, but Gold/Copper ingredients that do not match another material rule currently fall back to:
>
> ```text
> minorCraftCost
> ```
>
> With the default config, that means a base material cost of `0` before `minimumCraftCost` is applied.

---

# Recipe Difficulty

Recipe difficulty is determined by the **crafted output item**, using Eroded item tags.

Current tags:

```text
#eroded:simple
#eroded:normal
#eroded:complex
```

The resolver explicitly checks:

1. `#eroded:simple`
2. `#eroded:normal`

Anything else falls back to:

```text
Complex
```

The `#eroded:complex` tag is therefore useful for documentation/data organization, but an unclassified output also becomes Complex automatically.

---

## Simple

Default Energy multiplier:

```text
0.80×
```

Examples currently tagged Simple include:

- planks
- logs
- wool
- sand
- dirt
- stone bricks
- Stick
- Torch
- selected compatible mod items

---

## Normal

Default Energy multiplier:

```text
1.00×
```

Examples include:

- pickaxes
- axes
- shovels
- hoes
- swords
- armor
- selected modded tools and meals

---

## Complex

Default Energy multiplier:

```text
1.30×
```

Examples explicitly tagged Complex include:

- Anvil
- Smithing Table
- Enchanting Table
- Beacon
- Ender Chest
- Netherite Ingot
- selected advanced modded items

Any output that is neither Simple nor Normal also currently resolves as Complex.

---

# Normal Crafting Energy Formula

The normal Crafting Table formula is approximately:

```text
Highest Input Material Cost
× Recipe Difficulty Multiplier
× Predicted Quality Multiplier
```

The result is rounded and then clamped to at least:

```text
minimumCraftCost
```

Example:

```text
Highest input tier = Iron = 3
Difficulty = Complex = 1.30
Predicted Quality = Poor = 1.10

3 × 1.30 × 1.10
= 4.29
≈ 4 Energy
```

---

# minimumCraftCost

Default:

```json
"minimumCraftCost": 1
```

Minimum allowed value:

```text
0
```

Even if the material resolver returns:

```text
0
```

the normal crafting result still costs at least `minimumCraftCost`.

With the default:

```text
minimumCraftCost = 1
```

a successful Eroded-processed craft costs at least:

```text
1 Energy
```

when crafting Energy is enabled.

---

# Quality Energy Multipliers

These apply only to normal Crafting Table results when:

- `quality.enabled = true`
- the result supports Eroded Quality

Default:

| Predicted Quality | Multiplier |
|---|---:|
| Poor | `1.10×` |
| Standard | `1.00×` |
| Excellent | `0.90×` |

If Quality is disabled, normal crafting skips the Quality multiplier entirely.

It does **not** automatically apply the Standard `1.00` branch; mathematically the result is equivalent with the default value, but this matters if `standardQualityEnergyMultiplier` is customized.

---

# Not Enough Energy

Normal crafting checks:

```text
energy.json → server.core.blockWorkAtZero
```

When it is:

```json
true
```

and the player cannot afford the calculated cost:

- the crafting result is blocked
- Energy is not consumed
- the player receives an Energy warning

When:

```json
"blockWorkAtZero": false
```

the affordability block is skipped.

The craft can then consume the player's remaining Energy down to:

```text
0
```

which triggers the normal Energy Collapse.

See:

[[Energy & Stamina Config]]

---

# Quality

Default:

```json
"quality": {
  "enabled": true,
  "qualityPoorToStandard": 40.0,
  "qualityStandardToExcellent": 120.0,
  "inputQualityInfluence": 15.0,
  "poorInputBlockExcellentBelow": 0.5,
  "poorDurabilityMultiplier": 0.65,
  "standardDurabilityMultiplier": 1.0,
  "excellentDurabilityMultiplier": 1.4,
  "poorRepairMultiplier": 0.80,
  "standardRepairMultiplier": 1.0,
  "excellentRepairMultiplier": 1.15
}
```

---

## Quality Settings

| Setting | Default | Meaning |
|---|---:|---|
| `quality.enabled` | `true` | Enables new Crafting Quality calculation and Anvil Quality integration. |
| `quality.qualityPoorToStandard` | `40.0` | Effective score required for Standard. |
| `quality.qualityStandardToExcellent` | `120.0` | Effective score required for Excellent. |
| `quality.inputQualityInfluence` | `15.0` | Maximum positive/negative score shift produced by average input Quality at the normal 0–2 Quality scale. |
| `quality.poorInputBlockExcellentBelow` | `0.5` | Input-quality threshold below which Excellent is capped to Standard. |
| `quality.poorDurabilityMultiplier` | `0.65` | Durability multiplier applied when Poor is written to an item. |
| `quality.standardDurabilityMultiplier` | `1.0` | Durability multiplier applied when Standard is written to an item. |
| `quality.excellentDurabilityMultiplier` | `1.4` | Durability multiplier applied when Excellent is written to an item. |
| `quality.poorRepairMultiplier` | `0.80` | Configured Poor repair multiplier. Currently effectively unused because Poor items are blocked by the Anvil before repair output is created. |
| `quality.standardRepairMultiplier` | `1.0` | Repair amount multiplier for Standard input. |
| `quality.excellentRepairMultiplier` | `1.15` | Repair amount multiplier for Excellent input. |

---

# Which Items Receive Quality?

The current Crafting Table Quality system applies only when the result:

- is damageable
- is not a Block Item

Typical examples:

- tools
- weapons
- armor
- bows and other damageable equipment

Normal blocks and non-damageable materials do not receive Quality.

---

# Quality Score

The current formula uses:

```text
Woodworking CG + Smelting CG
```

not the average of the two.

Effective score:

```text
Woodworking CG
+ Smelting CG
+ (Average Input Quality - 1.0) × inputQualityInfluence
```

Each CG skill is hard-capped at:

```text
100
```

so the unmodified combined skill score ranges from:

```text
0–200
```

The CG maximum is currently hard-coded and is not configurable in `crafting.json`.

---

# Input Quality Values

Quality numeric values are:

| Quality | Numeric value |
|---|---:|
| Poor | `0.0` |
| Standard | `1.0` |
| Excellent | `2.0` |

---

# Important Input Quality Behavior

The current item-quality accessor returns:

```text
Standard
```

when an item does not explicitly carry an Eroded Quality component.

As a result, ordinary non-Quality ingredients effectively contribute:

```text
1.0 = Standard
```

to the current input-quality average.

This means the average is **not limited only to ingredients visibly carrying Quality lore**.

Example recipe inputs:

```text
Excellent Quality tool
Iron Ingot
Stick
```

are currently interpreted approximately as:

```text
2.0
1.0
1.0
```

rather than averaging only the Excellent tool.

This can dilute the influence of a Quality-bearing ingredient.

---

# inputQualityInfluence

Default:

```json
"inputQualityInfluence": 15.0
```

At the normal Quality scale:

### Average Poor

```text
(0 - 1) × 15 = -15 score
```

### Average Standard

```text
(1 - 1) × 15 = 0 score
```

### Average Excellent

```text
(2 - 1) × 15 = +15 score
```

---

# Quality Thresholds

Default:

```text
Effective score < 40
→ Poor

Effective score >= 40 and < 120
→ Standard

Effective score >= 120
→ Excellent
```

Validation requires:

```text
qualityStandardToExcellent >= qualityPoorToStandard
```

Both thresholds must be finite and non-negative.

---

# poorInputBlockExcellentBelow

Default:

```json
"poorInputBlockExcellentBelow": 0.5
```

Range:

```text
0.0–1.0
```

If:

```text
Average Input Quality < 0.5
```

and the effective score would otherwise produce Excellent, the result is forced to:

```text
Standard
```

This is a hard cap.

It does not prevent Standard Quality.

---

# Durability Multipliers

Default:

| Quality | Multiplier |
|---|---:|
| Poor | `0.65×` |
| Standard | `1.00×` |
| Excellent | `1.40×` |

When Quality is applied, Eroded World adjusts the item's:

```text
MAX_DAMAGE
```

component.

The current damage percentage is approximately preserved while maximum durability changes.

---

## Example

Vanilla durability:

```text
100
```

results in approximately:

```text
Poor      = 65
Standard  = 100
Excellent = 140
```

All durability multipliers must be finite and:

```text
>= 0
```

The runtime always keeps final maximum durability at least:

```text
1
```

---

# Important Durability Implementation Note

The current durability modifier uses the item's **current maximum durability** as its baseline.

That is correct for a freshly crafted vanilla item.

However, if Quality is applied again to an item that already has a modified `MAX_DAMAGE` value, the new multiplier is applied relative to that already modified maximum.

This can produce compounded durability behavior during later Quality rewrites such as Anvil degradation.

For example, an Excellent item already carrying increased maximum durability can be relabeled Standard without necessarily returning exactly to its original vanilla durability.

This is a current implementation detail worth keeping in mind when testing repairs.

---

# Repair Multipliers

Default:

```text
Poor      = 0.80×
Standard  = 1.00×
Excellent = 1.15×
```

These multipliers modify the repair amount calculated by the Anvil.

However:

```text
Poor items are currently blocked from Anvil processing.
```

Therefore:

```text
poorRepairMultiplier
```

does not normally get a chance to affect a completed Poor-item Anvil repair in this build.

---

# Anvil: Poor Quality

When:

```text
quality.enabled = true
```

an item whose current Quality resolves as:

```text
Poor
```

is blocked at the Anvil result-generation stage.

The output slot is cleared.

This prevents normal Anvil processing of Poor items.

---

# Anvil: Repair Effectiveness

For allowed input qualities:

```text
Standard  → standardRepairMultiplier
Excellent → excellentRepairMultiplier
```

Default:

```text
Standard  = 1.00×
Excellent = 1.15×
```

Excellent items therefore receive a larger calculated repair amount by default.

---

# Anvil: Quality Degradation

Whenever a valid Anvil output is taken while Quality integration is enabled:

```text
Excellent → Standard
Standard  → Poor
Poor      → Poor
```

The degradation is attached to the Anvil `onTake` path.

It is **not narrowly restricted to only durability-repair operations**.

Other valid Anvil transformations that reach the output-take path can therefore also pass through the same Quality-degradation logic.

---

# Anvil Energy Cost

Anvil Energy is approximately:

```text
Input Material Base Cost
× Predicted Quality Energy Multiplier
× 1.5
```

The result is rounded and clamped to at least:

```text
minimumCraftCost
```

Then the Anvil multiplies the result by:

```text
energy.json → server.core.energyPerSegment
```

So:

```text
Anvil Energy Cost =
segmentCost × max(1, energyPerSegment)
```

> [!NOTE]
> Normal Crafting Table Energy does **not** multiply its final cost by `energyPerSegment`.
>
> This extra multiplier is used by the current Anvil and Smithing integrations.

---

# Anvil Quality Used for Energy

Anvil Energy does not use the item's current input Quality directly.

It predicts a work Quality from:

```text
Woodworking CG + Smelting CG
```

with neutral input Quality:

```text
1.0
```

and uses the corresponding:

- Poor
- Standard
- Excellent

Energy multiplier.

---

# Smithing Energy Cost

Smithing Table Energy is approximately:

```text
Output Material Base Cost
× Predicted Quality Energy Multiplier
× 2.0
```

then:

```text
× max(1, energyPerSegment)
```

The predicted Quality also uses neutral input quality:

```text
1.0
```

---

# Smithing Quality / CG

The current Smithing handler primarily adds:

```text
Energy cost
```

It does **not** currently run the normal Crafting Table pipeline that:

- grants Crafting CG
- calculates input Quality
- applies new output Quality

So the `cg` and normal Crafting Quality config values do not currently make Smithing behave like a Crafting Table operation.

---

# CG

Default:

```json
"cg": {
  "enabled": true,
  "baseCgDamageable": 0.6,
  "baseCgGeneric": 0.1,
  "simpleRecipeCgMultiplier": 0.75,
  "normalRecipeCgMultiplier": 1.00,
  "complexRecipeCgMultiplier": 1.25
}
```

---

## CG Settings

| Setting | Default | Meaning |
|---|---:|---|
| `cg.enabled` | `true` | Enables CG gain from the normal Crafting Table pipeline. |
| `cg.baseCgDamageable` | `0.6` | Base CG gain for damageable crafted outputs. |
| `cg.baseCgGeneric` | `0.1` | Base CG gain for other crafted outputs. |
| `cg.simpleRecipeCgMultiplier` | `0.75` | CG multiplier for Simple outputs. |
| `cg.normalRecipeCgMultiplier` | `1.00` | CG multiplier for Normal outputs. |
| `cg.complexRecipeCgMultiplier` | `1.25` | CG multiplier for Complex outputs. |

All CG gain values and multipliers must be finite and:

```text
>= 0
```

---

# CG Skill Selection

Each successful processed craft currently grants one of two skills:

```text
WOODWORKING
SMELTING
```

---

## Smelting CG

The current resolver assigns Smelting to outputs whose IDs contain:

- `iron`
- `gold`
- `copper`
- `netherite`

It also explicitly assigns:

- Energy Drink
- Energy Stabilizer

to Smelting.

---

## Woodworking CG

Outputs whose IDs contain:

- `wood`
- `oak`
- `spruce`
- `birch`
- `jungle`
- `acacia`
- `dark_oak`
- `bamboo`

use Woodworking.

The Warding Lamp is also explicitly Woodworking.

---

## Fallback Skill

Anything not matched by the current Smelting or wood-name rules falls back to:

```text
WOODWORKING
```

This means many generic recipes that are not obviously woodworking still currently increase Woodworking CG.

---

# Base CG

The base is selected only from whether the output is damageable.

### Damageable

```text
baseCgDamageable = 0.6
```

### Non-damageable

```text
baseCgGeneric = 0.1
```

Then the recipe difficulty multiplier is applied.

---

# CG Diminishing Returns

After the configured base gain is calculated, the player's current skill applies a hard-coded diminishing-return formula:

```text
Multiplier = 1 - (Current CG / 120)
```

with a minimum of:

```text
0.05
```

Actual gain:

```text
Configured Base Gain
× Difficulty Multiplier
× Diminishing Multiplier
```

Each skill is hard-capped at:

```text
100 CG
```

Neither the:

```text
120
```

diminishing denominator nor the:

```text
100
```

maximum CG is currently configurable in `crafting.json`.

---

# CG Example

Damageable Normal output at low CG:

```text
0.6 × 1.00 ≈ 0.6 CG
```

At:

```text
60 CG
```

the diminishing multiplier is:

```text
1 - 60/120 = 0.5
```

so the same craft grants approximately:

```text
0.6 × 1.00 × 0.5
= 0.3 CG
```

---

# Crafting Order

The normal Crafting Table pipeline currently runs in this order:

1. check Vanilla XP Level requirement
2. calculate Energy cost
3. check Energy affordability when blocking is enabled
4. consume Energy
5. grant CG
6. save and synchronize CG
7. calculate final Quality
8. apply Quality and durability

This has an important consequence:

> The CG gained by the current craft can affect the final Quality of that same item.

The Energy cost, however, is predicted **before** that CG gain.

So a craft near a Quality threshold can:

- be charged using the old predicted Quality
- gain CG
- then receive a better final Quality

---

# Vanilla XP Level Requirement

The following Eroded items currently require:

```text
Vanilla XP Level 10
```

when their crafting result is taken:

- Warding Lamp
- Energy Drink
- Energy Stabilizer

The XP levels are not consumed.

This requirement is hard-coded in the current Crafting Service.

It is not configurable in `crafting.json`.

---

# Quality Disabled

If:

```json
"quality": {
  "enabled": false
}
```

normal Crafting Table results no longer receive new Eroded Quality.

Also:

- input Quality is not used for normal Crafting Energy prediction
- Anvil Quality block/degradation/repair multipliers are bypassed
- Anvil Energy uses Standard as the work-quality branch
- Smithing Energy uses Standard as the work-quality branch

Existing items with previously modified durability or Quality data are not automatically reset.

---

# CG Disabled

If:

```json
"cg": {
  "enabled": false
}
```

new crafting operations stop granting CG.

However, if Quality remains enabled, the Quality resolver still uses the player's **already stored** Woodworking and Smelting values.

Disabling CG does not automatically reset those skills to zero.

---

# Energy Disabled

If:

```json
"energy": {
  "enabled": false
}
```

Crafting, Anvil and Smithing Energy costs are skipped.

CG and Quality can continue functioning if their sections remain enabled.

---

# Validation

The current native config validator checks:

```text
energy.minimumCraftCost >= 0
energy.minorCraftCost >= 0
energy.woodCraftCost >= 0
energy.stoneCraftCost >= 0
energy.ironCraftCost >= 0
energy.diamondCraftCost >= 0
energy.netheriteCraftCost >= 0

energy.simpleRecipeEnergyMultiplier >= 0
energy.normalRecipeEnergyMultiplier >= 0
energy.complexRecipeEnergyMultiplier >= 0
energy.poorQualityEnergyMultiplier >= 0
energy.standardQualityEnergyMultiplier >= 0
energy.excellentQualityEnergyMultiplier >= 0

quality.qualityPoorToStandard >= 0
quality.qualityStandardToExcellent >= qualityPoorToStandard
quality.inputQualityInfluence >= 0
quality.poorInputBlockExcellentBelow = 0.0–1.0

quality.poorDurabilityMultiplier >= 0
quality.standardDurabilityMultiplier >= 0
quality.excellentDurabilityMultiplier >= 0

quality.poorRepairMultiplier >= 0
quality.standardRepairMultiplier >= 0
quality.excellentRepairMultiplier >= 0

cg.baseCgDamageable >= 0
cg.baseCgGeneric >= 0
cg.simpleRecipeCgMultiplier >= 0
cg.normalRecipeCgMultiplier >= 0
cg.complexRecipeCgMultiplier >= 0
```

Floating-point values must also be finite.

There are currently no explicit upper limits for most crafting multipliers.

Invalid values are rejected by Eroded World's native config system.

See:

[[Configuration Guide]]

---

# Recommended Tuning

## Make crafting consume less Energy

Reduce material costs:

```json
"ironCraftCost": 2,
"diamondCraftCost": 3,
"netheriteCraftCost": 4
```

or reduce difficulty multipliers:

```json
"simpleRecipeEnergyMultiplier": 0.60,
"normalRecipeEnergyMultiplier": 0.85,
"complexRecipeEnergyMultiplier": 1.10
```

---

## Make simple crafts free when their material tier is Minor

Set:

```json
"minimumCraftCost": 0
```

and keep:

```json
"minorCraftCost": 0
```

Recipes using a recognized higher material tier can still cost Energy.

---

## Make Excellent harder to reach

Increase:

```json
"qualityStandardToExcellent": 140.0
```

---

## Make Excellent easier to reach

Decrease:

```json
"qualityStandardToExcellent": 100.0
```

Remember that the core skill score is:

```text
Woodworking + Smelting
```

with a possible input-Quality adjustment.

---

## Make input Quality matter more

Increase:

```json
"inputQualityInfluence": 25.0
```

This expands the normal Poor-to-Excellent input adjustment from approximately:

```text
-15 / +15
```

to:

```text
-25 / +25
```

---

## Reduce durability differences

Example:

```json
"poorDurabilityMultiplier": 0.80,
"standardDurabilityMultiplier": 1.00,
"excellentDurabilityMultiplier": 1.20
```

---

## Make Excellent repairs stronger

Increase:

```json
"excellentRepairMultiplier": 1.30
```

This affects the Anvil repair amount while the Excellent item is still allowed to use the Anvil.

---

## Speed up CG progression

Increase:

```json
"baseCgDamageable": 0.8,
"baseCgGeneric": 0.15
```

The hard-coded diminishing-return curve still applies.

---

## Slow down CG progression

Decrease:

```json
"baseCgDamageable": 0.4,
"baseCgGeneric": 0.05
```

---

# Default Configuration Summary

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
    "simpleRecipeEnergyMultiplier": 0.80,
    "normalRecipeEnergyMultiplier": 1.00,
    "complexRecipeEnergyMultiplier": 1.30,
    "poorQualityEnergyMultiplier": 1.10,
    "standardQualityEnergyMultiplier": 1.00,
    "excellentQualityEnergyMultiplier": 0.90
  },
  "quality": {
    "enabled": true,
    "qualityPoorToStandard": 40.0,
    "qualityStandardToExcellent": 120.0,
    "inputQualityInfluence": 15.0,
    "poorInputBlockExcellentBelow": 0.5,
    "poorDurabilityMultiplier": 0.65,
    "standardDurabilityMultiplier": 1.0,
    "excellentDurabilityMultiplier": 1.4,
    "poorRepairMultiplier": 0.80,
    "standardRepairMultiplier": 1.0,
    "excellentRepairMultiplier": 1.15
  },
  "cg": {
    "enabled": true,
    "baseCgDamageable": 0.6,
    "baseCgGeneric": 0.1,
    "simpleRecipeCgMultiplier": 0.75,
    "normalRecipeCgMultiplier": 1.00,
    "complexRecipeCgMultiplier": 1.25
  }
}
```

---

# Current Implementation Notes

The following current-build behaviors are especially important when tuning this file:

- Quality uses `Woodworking + Smelting`, not their average.
- Ordinary ingredients without explicit Quality currently behave as Standard in the input-quality average.
- Gold and Copper do not currently have dedicated crafting Energy tiers.
- Poor items are blocked by the Anvil, so `poorRepairMultiplier` is effectively unused.
- Quality degradation runs on Anvil output take, not only on narrowly detected repair actions.
- Smithing currently uses crafting Energy but does not run the full CG/Quality pipeline.
- CG maximum `100` and its diminishing-return curve are hard-coded.
- repeated Quality application can use an already modified maximum durability as its new baseline.

---

# Related Pages

- [[Crafting & Quality]]
- [[Energy & Stamina]]
- [[Energy & Stamina Config]]
- [[Special Items & Blocks]]
- [[Loot System Config]]
- [[Configuration Guide]]
