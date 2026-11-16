Crafting in **Eroded World** is more than a vanilla recipe check.

Supported crafting actions can:

- consume Energy
- increase Crafting Growth (CG)
- apply item Quality
- use the Quality of input items
- require Vanilla XP Level 10 for selected special recipes

The system is server-authoritative. Energy cost, CG gain and final Quality are resolved by the server when the crafted result is taken.

---

> [!IMPORTANT]
> **Version 1.1.1 update — Material Mastery**
>
> Eroded World 1.1.1 introduced independent material-based experience progression for wood, leather, stone, iron, gold, diamond, and netherite. Players develop skills by crafting equipment of the corresponding material. Expected item quality can be previewed, and supported upgrades preserve item quality.
>
> The detailed **Woodworking / Smelting CG formulas and numeric examples below were documented for an earlier implementation**. They are retained as historical technical reference and may not accurately represent the current 1.1.1 calculation. Verify current formulas against the appropriate 1.1.1 source branch before using them for configuration or balancing.
>
> [Current Eroded World overview](https://mcstoryworld.cz/eroded-world/) · [Modrinth description](https://modrinth.com/mod/eroded-world) · [Source branches](https://github.com/MSWHendys/Eroded_World/branches)

---

# Crafting Growth (CG) – Legacy Reference

> **Historical documentation**
>
> Earlier Eroded World releases documented two
> Crafting Growth skills: Woodworking and Smelting.
>
> Version 1.1.1 introduced Material Mastery with
> separate progression for equipment materials.
>
> The formulas and numerical examples below describe
> the earlier CG implementation. They are preserved
> for reference and should not be treated as current
> 1.1.1 mechanics without source-code verification.

---

## Which Skill Gains CG?

The output item determines which skill receives the crafting progress.

### Smelting

Items associated with materials such as:

- Iron
- Gold
- Copper
- Netherite

normally grant **Smelting CG**.

Special Eroded World items:

- Energy Drink
- Energy Stabilizer

also grant Smelting CG.

### Woodworking

Wood-related outputs normally grant **Woodworking CG**.

Examples include item IDs containing:

- wood
- oak
- spruce
- birch
- jungle
- acacia
- dark_oak
- bamboo

The Warding Lamp also grants Woodworking CG.

### Fallback

If the output does not match one of the Smelting rules, it currently falls back to:

```text
Woodworking
```

This means Woodworking is the default CG category for otherwise unclassified crafting results.

---

# Recipe Difficulty

Crafted outputs are divided into three difficulty levels:

- **Simple**
- **Normal**
- **Complex**

The difficulty is determined by Eroded World item tags.

Current tags:

```text
#eroded:simple
#eroded:normal
#eroded:complex
```

If an item is not explicitly included in the Simple or Normal tags, the current resolver treats it as:

```text
Complex
```

---

## Simple Recipes

Examples include:

- planks
- logs
- wool
- sand-related items
- dirt-related items
- stone bricks
- sticks
- torches
- selected supported modded items

Default CG multiplier:

```text
0.75×
```

Default Energy multiplier:

```text
0.80×
```

---

## Normal Recipes

Examples include:

- pickaxes
- axes
- shovels
- hoes
- swords
- armor
- selected tools
- selected meals
- selected supported modded items

Default CG multiplier:

```text
1.00×
```

Default Energy multiplier:

```text
1.00×
```

---

## Complex Recipes

Examples include:

- Anvil
- Smithing Table
- Enchanting Table
- Beacon
- Ender Chest
- Netherite Ingot
- selected feast-type and advanced modded items

Items not explicitly classified as Simple or Normal also currently fall into this category.

Default CG multiplier:

```text
1.25×
```

Default Energy multiplier:

```text
1.30×
```

---

# CG Gain

Base CG depends on whether the crafted output is damageable.

Default base values:

| Output type | Base CG |
|---|---:|
| Damageable item | `0.6` |
| Generic item | `0.1` |

This base value is multiplied by recipe difficulty.

At 0 CG, the default theoretical gain is therefore:

| Output | Simple | Normal | Complex |
|---|---:|---:|---:|
| Damageable | `0.45` | `0.60` | `0.75` |
| Generic | `0.075` | `0.10` | `0.125` |

---

## Diminishing CG Progress

CG gain becomes slower as the relevant skill increases.

The current progression approximately follows:

```text
Gain multiplier = 1 - (Current CG / 120)
```

with a minimum multiplier of:

```text
0.05
```

The final skill value is capped at:

```text
100
```

This makes early CG progression faster and high-level progression intentionally slower.

---

# Item Quality

Supported crafted equipment can receive one of three Quality levels:

- **Poor**
- **Standard**
- **Excellent**

Quality is stored directly on the item and displayed in its lore / tooltip.

---

# Which Items Can Receive Quality?

Quality is applied only to items that are:

- damageable
- not Block Items

Typical examples include:

- tools
- weapons
- armor
- other durability-based equipment

Normal blocks, materials and food do not receive Eroded Crafting Quality simply because they were crafted.

---

# How Quality Is Calculated

The current Quality calculation uses:

1. **Woodworking CG**
2. **Smelting CG**
3. **average Quality of Quality-bearing input items**

The base skill score is:

```text
Woodworking CG + Smelting CG
```

This is a **sum**, not an average.

Because both skills can reach 100, the total skill score can reach:

```text
200
```

Default Quality thresholds:

```text
Poor → Standard: 40
Standard → Excellent: 120
```

---

# Input Quality

Only input items that already carry Eroded Quality are included in the input-Quality average.

Numeric values are:

| Input Quality | Value |
|---|---:|
| Poor | `0` |
| Standard | `1` |
| Excellent | `2` |

If none of the crafting ingredients carry Quality, the input average defaults to:

```text
1.0
```

which represents Standard and applies no bonus or penalty.

---

## Quality Formula

The current effective score is:

```text
Effective Score =
Woodworking CG
+ Smelting CG
+ (Average Input Quality - 1.0) × Input Quality Influence
```

Default input influence:

```text
15
```

So, for example:

### All Standard / no Quality inputs

```text
Average Input Quality = 1.0
Quality modifier = 0
```

### Poor inputs

```text
Average Input Quality = 0.0
Quality modifier = -15
```

### Excellent inputs

```text
Average Input Quality = 2.0
Quality modifier = +15
```

Input Quality therefore helps or hurts the final result, but player CG remains the main progression system.

---

# Default Quality Thresholds

After calculating the effective score:

| Effective score | Result |
|---|---|
| Below `40` | Poor |
| `40–119.999...` | Standard |
| `120+` | Excellent |

---

# Poor Inputs Can Block Excellent Quality

There is an additional safety rule.

Default:

```text
poorInputBlockExcellentBelow = 0.5
```

If the average Quality of Quality-bearing inputs is below:

```text
0.5
```

the result cannot become Excellent even if the effective score reaches the Excellent threshold.

Instead, it is capped at:

```text
Standard
```

This prevents extremely poor source equipment from being transformed directly into Excellent equipment through high CG alone.

---

# Quality Example

Suppose a player has:

```text
Woodworking CG = 45
Smelting CG = 55
```

Skill score:

```text
45 + 55 = 100
```

If the inputs have no Quality or average Standard Quality:

```text
Effective Score = 100
```

Result:

```text
Standard
```

If the Quality-bearing inputs average Excellent:

```text
100 + (2 - 1) × 15
= 115
```

The result is still:

```text
Standard
```

If the player instead has:

```text
Woodworking CG = 60
Smelting CG = 50
```

and Excellent inputs:

```text
60 + 50 + 15 = 125
```

the result becomes:

```text
Excellent
```

---

# Quality Effects

Quality currently changes **maximum durability**.

It does not automatically change:

- attack damage
- mining damage
- armor points

Default durability multipliers:

| Quality | Maximum durability |
|---|---:|
| Poor | `65%` |
| Standard | `100%` |
| Excellent | `140%` |

Example using an item with vanilla maximum durability of 100:

| Quality | Resulting durability |
|---|---:|
| Poor | `65` |
| Standard | `100` |
| Excellent | `140` |

When Quality is applied to an already damaged item, Eroded World preserves approximately the same damage percentage while changing the maximum durability.

---

# Crafting Energy Cost

Crafting can consume Energy.

The Energy cost is determined from:

1. the most expensive material tier among the recipe inputs
2. recipe difficulty
3. predicted output Quality
4. configured minimum craft cost

The default minimum cost is:

```text
1 Energy
```

---

# Material Tier Cost

The current resolver looks at all crafting inputs and uses the **highest material-tier cost** found.

Default base costs:

| Material tier | Cost |
|---|---:|
| Minor / other | `0` |
| Wood | `1` |
| Stone | `2` |
| Iron | `3` |
| Diamond | `4` |
| Netherite | `5` |

For example, a recipe containing both wood and iron uses the Iron base cost:

```text
3
```

The costs are not added together for every ingredient.

The highest detected tier is used as the base.

---

# Difficulty Energy Multiplier

Default multipliers:

| Difficulty | Multiplier |
|---|---:|
| Simple | `0.80×` |
| Normal | `1.00×` |
| Complex | `1.30×` |

---

# Predicted Quality Energy Multiplier

Crafting cost is also modified by the predicted item Quality.

Default:

| Predicted Quality | Energy multiplier |
|---|---:|
| Poor | `1.10×` |
| Standard | `1.00×` |
| Excellent | `0.90×` |

This means better crafting skill can slightly reduce the Energy cost of a high-quality result, while Poor work is slightly more demanding.

---

# Crafting Energy Formula

The normal crafting cost is approximately:

```text
Highest Input Material Cost
× Difficulty Multiplier
× Predicted Quality Multiplier
```

The result is rounded and cannot fall below:

```text
minimumCraftCost
```

which is `1` by default.

---

## Example

Suppose a Normal recipe contains Iron as its highest material tier and is predicted to produce Standard Quality.

```text
Iron base cost = 3
Normal multiplier = 1.00
Standard Quality multiplier = 1.00

3 × 1.00 × 1.00 = 3 Energy
```

A Complex version predicted as Poor would use approximately:

```text
3 × 1.30 × 1.10
= 4.29
≈ 4 Energy
```

subject to Minecraft/Java rounding used by the mod.

---

# Not Enough Energy

If the Energy system is enabled and the player cannot afford the calculated craft cost, crafting can be blocked.

With the default Energy configuration:

```text
blockWorkAtZero = true
```

the result cannot be taken when the required Energy is unavailable.

The player receives a warning that there is not enough Energy to craft.

See:

[[Energy & Stamina]]

---

# Quality Is Applied After CG Gain

During a normal crafting operation, the current sequence is approximately:

1. check Vanilla XP requirement
2. calculate Energy cost
3. check and consume Energy
4. grant CG
5. save and synchronize CG
6. calculate final Quality
7. apply Quality to the result

This means the CG gained from the current craft can contribute to the final Quality of that same crafted item.

The Energy cost is calculated earlier using the predicted Quality based on the skill state before that CG gain.

---

# Vanilla XP Level 10 Recipes

Three current Eroded World recipes require:

```text
Vanilla XP Level 10
```

They are:

- Energy Drink
- Energy Stabilizer
- Warding Lamp

The requirement is checked when the player attempts to take the crafting result.

The levels are **not consumed**.

Having Level 10 is only a requirement.

See:

[[Special Items & Blocks]]

---

# Anvil Behavior

The Anvil is integrated with both Energy and Quality.

The current system affects Quality-bearing items in several ways.

---

## Poor Items

A **Poor** Quality item cannot currently be processed through the Anvil.

The output slot is blocked.

This is stronger than merely receiving a weaker repair.

For practical gameplay:

```text
Poor = no further Anvil processing
```

---

## Standard Items

A Standard item uses the default repair amount multiplier:

```text
1.00×
```

After a successful Anvil operation, its Quality becomes:

```text
Standard → Poor
```

---

## Excellent Items

Excellent items receive the default repair amount multiplier:

```text
1.15×
```

After a successful Anvil operation:

```text
Excellent → Standard
```

---

# Quality Degradation

The Quality degradation path is therefore:

```text
Excellent → Standard → Poor
```

A later Anvil attempt on the resulting Poor item is blocked.

This makes Excellent equipment more durable and more repair-friendly, but not permanently renewable.

---

# Anvil Energy Cost

Anvil work also consumes Energy.

Its current Energy calculation uses approximately:

```text
Base Material Cost
× Quality Energy Multiplier
× 1.5
```

The result is rounded, respects the configured minimum craft cost and is then multiplied by:

```text
energyPerSegment
```

from `energy.json`.

If the player cannot afford the Energy and work blocking is enabled, the Anvil operation is cancelled.

---

# Important Anvil Note

The current implementation applies the Quality degradation when an Anvil output is taken.

This means the behavior is tied to the Anvil operation itself, not only to a narrowly detected "repair" action.

As a result, operations such as other valid Anvil transformations may also pass through the same Quality-degradation logic.

---

# Smithing Table

Smithing Table operations are also connected to Energy.

The current Smithing Energy cost is approximately:

```text
Output Material Cost
× Predicted Quality Energy Multiplier
× 2.0
```

and is multiplied by `energyPerSegment`.

If the player cannot afford the cost and Energy work blocking is enabled, the Smithing result cannot be taken.

The current Smithing handler does **not** run the normal CraftingService CG-gain and final-Quality calculation used by the Crafting Table.

Its primary Eroded integration in this build is the Energy cost.

---

# Quality Lore

Items carrying Eroded Quality receive a tooltip/lore line showing their Quality.

Examples:

```text
Crafting quality: Poor
Crafting quality: Standard
Crafting quality: Excellent
```

The text is localized by the mod.

---

# Persistent CG

Woodworking and Smelting CG are stored in persistent player data.

They survive:

- logout
- reconnect
- normal server restart

Both skills are clamped to:

```text
0–100
```

---

# Recipe Tags and Mod Compatibility

Recipe difficulty is based on **output item tags**, not on the vanilla recipe's ingredient count.

Eroded World includes compatibility entries for selected items from supported mods in its:

```text
#eroded:simple
#eroded:normal
#eroded:complex
```

tags.

Optional tag entries do not require those mods to be installed.

Items from other mods that are not classified by these tags currently fall back to:

```text
Complex
```

difficulty.

---

# Default Gameplay Values

## CG

| Setting | Default |
|---|---:|
| Maximum CG per skill | `100` |
| Base CG – damageable item | `0.6` |
| Base CG – generic item | `0.1` |
| Simple CG multiplier | `0.75` |
| Normal CG multiplier | `1.00` |
| Complex CG multiplier | `1.25` |

## Quality

| Setting | Default |
|---|---:|
| Poor → Standard | `40` |
| Standard → Excellent | `120` |
| Input Quality influence | `15` |
| Poor-input Excellent block threshold | `0.5` |
| Poor durability | `0.65×` |
| Standard durability | `1.00×` |
| Excellent durability | `1.40×` |
| Standard repair amount | `1.00×` |
| Excellent repair amount | `1.15×` |

## Crafting Energy

| Setting | Default |
|---|---:|
| Minimum craft cost | `1` |
| Minor | `0` |
| Wood | `1` |
| Stone | `2` |
| Iron | `3` |
| Diamond | `4` |
| Netherite | `5` |
| Simple difficulty | `0.80×` |
| Normal difficulty | `1.00×` |
| Complex difficulty | `1.30×` |
| Poor Quality | `1.10×` |
| Standard Quality | `1.00×` |
| Excellent Quality | `0.90×` |

---

# Configuration

Crafting and Quality settings are stored in:

```text
config/ErodedWorld/crafting.json
```

For the full configuration reference, see:

[[Crafting & Quality Config]]

For Energy behavior, see:

[[Energy & Stamina]]

For special Eroded recipes, see:

[[Special Items & Blocks]]

For Eroded loot Quality behavior, see:

[[Loot System Config]]
