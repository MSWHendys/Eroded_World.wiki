# Crafting & Quality

Crafting in **Eroded World** is more than a vanilla recipe check. Depending on the action and configuration, crafting and workstation operations can consume Energy, grant experience, apply equipment Quality, and react to the Quality of input items.

> [!IMPORTANT]
> **Eroded World 1.1.1 — verified crafting mechanics**
>
> **Crafting Growth (CG)** and **Material Mastery** are **two separate, active progression systems**. Woodworking and Smelting CG still increase through crafting and affect Energy gained from food. **Material Mastery**, rather than the sum of those CG skills, determines crafted equipment Quality.
>
> The information below reflects the default settings found in the **1.1.1 JAR builds for Minecraft 1.21.6–1.21.11 and 26.1–26.4-snapshot-3**. Server configuration may change these values. Static JAR inspection does not replace in-game testing.

**Quick links:** [Official website](https://mcstoryworld.cz/eroded-world/) · [Complete guide](https://mcstoryworld.cz/instructions/) · [Modrinth](https://modrinth.com/mod/eroded-world) · [Source branches](https://github.com/MSWHendys/Eroded_World/branches)

---

## 1. Two Progression Systems

| System | Tracks | Primary role in 1.1.1 |
|---|---|---|
| **Crafting Growth (CG)** | Woodworking and Smelting | Crafting progression; contributes to the Energy restored by food |
| **Material Mastery** | Wood, Leather, Stone, Gold, Iron, Diamond, Netherite and Other | Determines the Quality of applicable crafted equipment |

Both systems are stored as player progression and can reach **100 points per category** by default. Mastery in one material does not automatically raise mastery in another.

**Important:** Old Quality examples that add `Woodworking CG + Smelting CG` and use thresholds of **40 / 120** do **not** describe the current equipment Quality calculation.

---

## 2. Crafting Growth (CG)

The original **Woodworking** and **Smelting** skills remain active in version 1.1.1. The output item determines which CG category receives progress.

### Which Skill Gains CG?

**Smelting** usually applies to outputs associated with materials such as:

- Iron
- Gold
- Copper
- Netherite

Special Eroded World recipes such as **Energy Drink** and **Energy Stabilizer** also grant Smelting CG.

**Woodworking** usually applies to wood-related outputs, including item IDs containing names such as:

- `wood`, `oak`, `spruce`, `birch`
- `jungle`, `acacia`, `dark_oak`, `bamboo`

The **Warding Lamp** also grants Woodworking CG. When an output does not match the Smelting selection rules, the CG resolver can fall back to Woodworking.

These are examples of the classification rules, not a complete registry of every supported item.

### CG Gain

Default base values:

| Crafted output | Base CG |
|---|---:|
| Damageable equipment | `0.6` |
| Other items | `0.1` |

The recipe difficulty multiplier is applied to this base gain:

| Difficulty | CG multiplier |
|---|---:|
| Simple | `0.75×` |
| Normal | `1.00×` |
| Complex | `1.25×` |

As CG rises, additional progress slows:

```text
CG gained = Base CG
          × Recipe difficulty multiplier
          × max(0.05, 1 - Current CG / 120)
```

CG is capped at **100** for each skill by default.

For example, a **Normal** damageable item crafted with **0 CG** grants approximately:

```text
0.6 × 1.00 × 1.00 = 0.6 CG
```

### Food Energy Bonus

Both CG skills still have a gameplay effect: they increase the Energy restored from food.

```text
Food Energy multiplier =
    1 + ((Woodworking CG + Smelting CG) / 2) / 400
```

| Woodworking | Smelting | Food Energy multiplier |
|---:|---:|---:|
| `0` | `0` | `1.00×` |
| `50` | `50` | `1.125×` |
| `100` | `100` | `1.25×` |

At the maximum of both CG skills, the calculated bonus is **25%** before any applicable rounding or other modifiers.

> [!NOTE]
> CG is not removed or historical. Only its **former role as the basis of equipment Quality** has been replaced by Material Mastery.

---

## 3. Material Mastery

**Material Mastery** is independent progression for equipment materials. It is used when determining the Quality of supported crafted items.

### Material Categories

| Material | Default mastery gain multiplier |
|---|---:|
| Wood | `4.00×` |
| Leather | `3.50×` |
| Stone | `3.00×` |
| Gold | `2.75×` |
| Iron | `2.25×` |
| Diamond | `1.75×` |
| Netherite | `1.25×` |
| Other | `1.00×` |

Equipment is assigned to a material category using the mod's material resolver, which includes item-ID checks and special cases. **Other** is the fallback category. This is not a universal material registry for every third-party mod.

### Gaining Material Mastery

Mastery increases when the player crafts supported **damageable equipment**. Ordinary blocks and non-damageable materials do not automatically receive equipment Quality or equipment Mastery progression.

The default gain follows:

```text
Mastery gained = Base damageable CG (0.6)
               × Recipe difficulty multiplier
               × Material gain multiplier
               × max(0.05, 1 - Current Mastery / (Max Mastery × 1.2))
```

Default `Max Mastery = 100`.

**Example: Iron equipment**

A Normal iron tool crafted at Iron Mastery `0` gains approximately:

```text
0.6 × 1.00 × 2.25 × 1.00 = 1.35 Iron Mastery
```

The progression slows as Iron Mastery increases. Progress in Iron does not raise Diamond or Netherite Mastery.

### Crafting Preview and Result

The mod contains a crafting preview system that can estimate the expected Quality of an eligible result. In normal crafting, Material Mastery is awarded **before final Quality is applied**, so the experience from the current craft can contribute to that item's final Quality. The preview accounts for the predicted progression.

---

## 4. Recipe Difficulty

Eroded World categorizes recipes using **output item tags**, rather than simply counting recipe ingredients:

```text
#eroded:simple
#eroded:normal
#eroded:complex
```

| Difficulty | Typical examples | CG / Mastery multiplier | Energy multiplier |
|---|---|---:|---:|
| Simple | Planks, sticks, torches and selected basic materials | `0.75×` | `0.80×` |
| Normal | Tools, weapons, armor and selected meals | `1.00×` | `1.00×` |
| Complex | Anvils, advanced workstations, beacons and selected advanced items | `1.25×` | `1.30×` |

When a supported item is not classified as Simple or Normal, the resolver can use **Complex** as the fallback difficulty.

The mod includes optional tag entries for selected third-party mod items. Those entries do not require the corresponding mods to be installed.

---

## 5. Equipment Quality

Eroded World applies Quality to eligible **damageable, non-block equipment**, such as tools, weapons and armor. Quality is stored on the item and displayed in its localized tooltip.

The three Quality tiers are:

- **Poor**
- **Standard**
- **Excellent**

### Current Quality Formula (1.1.1)

```text
Effective Quality Score =
    Mastery of the output item's material
    + (Average Input Quality - 1.0) × Input Quality Influence
```

The default **Input Quality Influence** is `15`.

**Woodworking and Smelting CG are not added to this score.**

### Input Quality

Only ingredients that already carry Eroded World Quality are included in the input-Quality average.

| Input Quality | Numeric value |
|---|---:|
| Poor | `0` |
| Standard | `1` |
| Excellent | `2` |

If none of the ingredients has Quality, the average is **1.0 (neutral)**.

| Input Quality average | Score adjustment (default influence `15`) |
|---|---:|
| `0.0` (Poor) | `−15` |
| `1.0` (Standard / neutral) | `0` |
| `2.0` (Excellent) | `+15` |

### Current Quality Thresholds

| Effective score | Result |
|---|---|
| Below `20` | **Poor** |
| `20` to below `60` | **Standard** |
| `60` or higher | **Excellent** |

These are configurable defaults, not universal fixed values.

### Poor Inputs Can Block Excellent

The default setting `poorInputBlockExcellentBelow = 0.5` prevents an **Excellent** result when the average of Quality-bearing inputs is **below 0.5**, even if the effective Quality score otherwise reaches the Excellent threshold.

In this situation, the maximum result is **Standard**.

### Quality Examples

**Example A — Iron Mastery 45, neutral inputs**

```text
Effective Score = 45 + (1.0 - 1.0) × 15
                = 45
Result          = Standard
```

**Example B — Iron Mastery 50, Excellent inputs**

```text
Effective Score = 50 + (2.0 - 1.0) × 15
                = 65
Result          = Excellent
```

**Example C — Iron Mastery 65, Poor inputs**

```text
Effective Score = 65 + (0.0 - 1.0) × 15
                = 50
Result          = Standard
```

Even if the effective score were `60` or higher, the Poor-input safeguard could still prevent Excellent when the average is below `0.5`.

> [!NOTE]
> These examples use an assumed **current Mastery value** to demonstrate the Quality formula. On an actual craft, the newly earned Mastery may also contribute to the result.

### Durability Effects

By default, Quality changes **maximum durability**, not the item's basic attack damage, armor points or mining damage.

| Quality | Maximum durability multiplier |
|---|---:|
| Poor | `0.65×` (65%) |
| Standard | `1.00×` (100%) |
| Excellent | `1.40×` (140%) |

For equipment with a base maximum durability of `100`, the corresponding values are approximately `65`, `100` and `140`. When Quality is applied to an already damaged item, the mod attempts to preserve approximately the same damage percentage while adjusting maximum durability.

---

## 6. Crafting Energy Cost

Crafting may consume Energy. The normal crafting cost depends on:

1. The **highest material-tier cost** among the recipe inputs.
2. The **recipe difficulty multiplier**.
3. The **predicted output Quality multiplier**.
4. The configured **minimum craft cost**.

The input material costs are **not summed**. The highest detected tier provides the base.

### Material Costs

| Material tier | Base Energy cost |
|---|---:|
| Minor / other | `0` |
| Wood | `1` |
| Stone | `2` |
| Iron | `3` |
| Diamond | `4` |
| Netherite | `5` |

For example, a recipe using both wood and iron takes **Iron (`3`)** as its highest material-tier base cost.

### Predicted Quality Multipliers

| Predicted Quality | Energy multiplier |
|---|---:|
| Poor | `1.10×` |
| Standard | `1.00×` |
| Excellent | `0.90×` |

### Approximate Crafting Cost

```text
Crafting Energy Cost ≈
    Highest Input Material Cost
    × Recipe Difficulty Energy Multiplier
    × Predicted Quality Energy Multiplier
```

The result is rounded by the implementation and cannot fall below `minimumCraftCost` (default **1 Energy**).

**Example — Normal iron recipe, predicted Standard**

```text
3 × 1.00 × 1.00 = 3 Energy
```

**Example — Complex iron recipe, predicted Poor**

```text
3 × 1.30 × 1.10 = 4.29
Rounded ≈ 4 Energy
```

The exact final amount depends on the implementation's rounding and the active server configuration.

### Not Enough Energy

If Energy-based work blocking is enabled, the player may be prevented from taking the result when insufficient Energy is available. The Energy configuration includes `blockWorkAtZero`, enabled by default.

See [[Energy & Stamina]] and [[Energy & Stamina Config]].

### Order of a Normal Craft

The usual server-authoritative sequence is approximately:

1. Check special recipe requirements (where applicable).
2. Calculate and validate Energy cost using predicted Quality.
3. Consume the applicable Energy.
4. Grant and synchronize crafting progression, including CG and applicable Material Mastery.
5. Calculate and apply final equipment Quality.

This is why the predicted cost can use the pre-craft progression state while the final Quality can benefit from the progression earned during the craft.

---

## 7. Special Recipes: Vanilla XP Level 10

These Eroded World recipes require the player to have at least **Vanilla XP Level 10** when taking the crafting result:

- **Energy Drink**
- **Energy Stabilizer**
- **Warding Lamp**

The requirement checks the player's level; **it does not consume ten XP levels**.

See [[Special Items & Blocks]].

---

## 8. Anvil: Repair and Quality Degradation

The Anvil has its own Energy and equipment-Quality behavior.

### Durability Repairs

For eligible durability repairs:

- **Poor:** Cannot be repaired further; the relevant result is blocked.
- **Standard:** Uses a default `1.00×` repair-amount multiplier. A successful repair degrades Quality to **Poor**.
- **Excellent:** Uses a default `1.15×` repair-amount multiplier. A successful repair degrades Quality to **Standard**.

```text
Excellent → Standard → Poor
```

This is a **repair degradation path**. The previous Wiki statement that *every* Anvil operation degrades Quality was too broad. Non-repair operations, such as eligible transformations without durability repair, can preserve the original Quality.

### Anvil Energy

The Anvil Energy calculation uses a material cost, a Quality multiplier and a work-station multiplier. In the inspected build, the approximate formula includes:

```text
Anvil work cost ≈
    Base Material Cost × Quality Energy Multiplier × 1.5
```

After rounding and minimum-cost handling, the result is scaled according to the relevant Energy configuration, including `energyPerSegment` from `energy.json`. Insufficient Energy can block the operation when work blocking is enabled.

---

## 9. Grindstone

The Grindstone is also integrated with the equipment-Quality system.

- Combining two compatible, damaged items carrying Eroded Quality can count as a repair and **reduce Quality**.
- A repair that would produce a blocked **Poor** result is not allowed under the applicable rules.
- An operation that is not a combined durability repair can **preserve existing Quality**.
- The default Grindstone Energy cost is configurable (`grindstoneEnergyCost`, default `1`).

The behavior depends on the specific operation and items, so not every Grindstone use is a Quality-degrading repair.

---

## 10. Smithing Table and Diamond → Netherite

Version 1.1.1 integrates the Smithing Table with **Energy, Material Mastery and Quality**. It is **not** limited to charging Energy as described in older documentation.

For a supported **Diamond → Netherite** equipment upgrade, the resulting Quality depends on the player's **Netherite Material Mastery**:

| Input Quality | Netherite Mastery | Output Quality |
|---|---|---|
| Poor | Any | Poor |
| Standard | Below `30` | Poor |
| Standard | `30` or higher | Standard |
| Excellent | Below `75` | Standard |
| Excellent | `75` or higher | Excellent |

For example, an Excellent Diamond sword upgraded at Netherite Mastery `60` becomes **Standard**. With Netherite Mastery `75` or higher, its **Excellent** Quality is preserved under the default upgrade rules.

The Smithing Table also applies an Energy cost. Its approximate work-cost calculation includes:

```text
Smithing Energy Cost ≈
    Output Material Cost
    × Predicted Quality Energy Multiplier
    × 2.0
```

The result is further scaled according to the Energy settings, including `energyPerSegment`. Low Energy can block taking the output when work blocking is enabled.

> [!NOTE]
> The table above describes the confirmed **Diamond → Netherite** preservation rules; it does not claim that every modded Smithing recipe uses the same thresholds.

---

## 11. Stonecutter, Loom and Cartography Table

### Stonecutter

Stonecutter Energy cost is based on the **hardness of the output block**:

```text
Stonecutter Energy Cost =
    ceil(Output Block Hardness × stonecutterHardnessMultiplier)
```

The cost is bounded by the configured limits:

| Setting | Default |
|---|---:|
| `stonecutterHardnessMultiplier` | `1.0` |
| `stonecutterMinEnergyCost` | `1` |
| `stonecutterMaxEnergyCost` | `4` |

### Other Workstations

| Workstation | Default Energy cost setting |
|---|---:|
| Loom | `loomEnergyCost = 1` |
| Cartography Table | `cartographyEnergyCost = 1` |
| Grindstone | `grindstoneEnergyCost = 1` |

These are configured separately from the normal Crafting Table material-tier formula.

---

## 12. Quality Tooltips and Persistent Progression

Equipment carrying Eroded Quality displays a localized Quality line, for example:

```text
Crafting quality: Poor
Crafting quality: Standard
Crafting quality: Excellent
```

The text is localized for the player's language.

Woodworking and Smelting CG, as well as the applicable Material Mastery values, are stored in persistent player progression. They are designed to survive logout, reconnect and normal server restarts.

---

## 13. Default Gameplay Values (1.1.1)

The tables below summarize important **defaults**; actual values may differ when a server administrator changes configuration.

### Crafting Growth (CG)

| Setting | Default |
|---|---:|
| Maximum CG per skill | `100` |
| Damageable output base CG | `0.6` |
| Generic output base CG | `0.1` |
| Simple CG multiplier | `0.75×` |
| Normal CG multiplier | `1.00×` |
| Complex CG multiplier | `1.25×` |

### Material Mastery

| Setting | Default |
|---|---:|
| Maximum Mastery per material | `100` |
| Poor → Standard threshold | `20` |
| Standard → Excellent threshold | `60` |
| Input Quality influence | `15` |
| Poor-input Excellent block threshold | `0.5` |
| Netherite mastery to preserve Standard | `30` |
| Netherite mastery to preserve Excellent | `75` |

Material gain multipliers are listed in [Material Categories](#material-categories).

### Equipment Quality and Repairs

| Setting | Default |
|---|---:|
| Poor maximum durability | `0.65×` |
| Standard maximum durability | `1.00×` |
| Excellent maximum durability | `1.40×` |
| Standard repair amount | `1.00×` |
| Excellent repair amount | `1.15×` |

### Crafting Energy

| Setting | Default |
|---|---:|
| Minimum craft cost | `1` |
| Minor / other material cost | `0` |
| Wood cost | `1` |
| Stone cost | `2` |
| Iron cost | `3` |
| Diamond cost | `4` |
| Netherite cost | `5` |
| Simple recipe multiplier | `0.80×` |
| Normal recipe multiplier | `1.00×` |
| Complex recipe multiplier | `1.30×` |
| Poor Quality multiplier | `1.10×` |
| Standard Quality multiplier | `1.00×` |
| Excellent Quality multiplier | `0.90×` |

---

## 14. Configuration and Related Wiki Pages

Crafting, CG, Mastery, Quality and workstation settings are stored under:

```text
config/ErodedWorld/crafting.json
```

Some Energy behavior is configured separately in:

```text
config/ErodedWorld/energy.json
```

See these Wiki pages for additional instructions:

- [[Crafting & Quality Config]]
- [[Energy & Stamina]]
- [[Energy & Stamina Config]]
- [[Special Items & Blocks]]
- [[Loot System Config]]
- [[Configuration Guide]]

---

> [!NOTE]
> **Version and verification scope:** The values and supported behavior here are based on a static review of the official 1.1.1 JAR files for both Minecraft version families. Actual game/server behavior should be validated on the matching Minecraft, Fabric Loader and Fabric API versions. For historical releases, consult their corresponding source branch and release documentation.
