# energy.json

Configuration file:

```text
config/ErodedWorld/energy.json
```

This file controls the main Energy system, mining Energy consumption, Energy-based mining speed, regeneration, food recovery, Energy Collapse, warnings and the Energy HUD.

> [!NOTE]
> Sprinting and dodging use Energy as well, but their individual costs are configured in `combat.json`.
>
> See [[Combat & Movement Config]].

---

# Server Settings

## Global Energy settings

| Setting | Default | Meaning |
|---|---:|---|
| `server.enabled` | `true` | Master switch for the server-side Energy system. |
| `server.fatigueWhenExhausted` | `true` | Enables the legacy Mining Fatigue fallback when exhausted if Energy-based mining speed scaling is disabled. |

### `server.enabled`

When disabled, Energy consumption and normal Energy restrictions are bypassed.

```json
"enabled": true
```

---

# Core

```json
"core": {
  "maxEnergy": 100,
  "energyPerSegment": 1,
  "blockWorkAtZero": true
}
```

| Setting | Default | Meaning |
|---|---:|---|
| `server.core.maxEnergy` | `100` | Maximum Energy a player can have. |
| `server.core.energyPerSegment` | `1` | Amount of Energy restored per regeneration interval and multiplier used by some work costs such as anvil and smithing operations. |
| `server.core.blockWorkAtZero` | `true` | Prevents supported work actions when the player cannot afford their Energy cost. |

> [!IMPORTANT]
> Mining at zero Energy is primarily controlled by `server.mining.allowMiningAtZero` when mining speed scaling is enabled.
>
> `blockWorkAtZero` is also used by crafting, anvils and smithing.

---

# Mining

The current mining system uses deterministic accumulated work.

The old probability-based:

```text
server.core.miningCost
```

setting no longer exists.

Mining is divided into two profiles:

- **Hard Blocks**
- **Soft Blocks**

Each profile defines how many normally mined blocks consume one Energy and how heavily inefficient tools increase the cost.

---

## General mining settings

```json
"mining": {
  "enabled": true,
  "pausePassiveRegenWhileMining": true,
  "speedScalingEnabled": true,
  "fullSpeedFromPercent": 51,
  "reducedSpeedFromPercent": 21,
  "reducedSpeedPercent": 50,
  "criticalSpeedPercent": 10,
  "allowMiningAtZero": true
}
```

| Setting | Default | Meaning |
|---|---:|---|
| `server.mining.enabled` | `true` | Enables Energy consumption caused by mining. |
| `server.mining.pausePassiveRegenWhileMining` | `true` | Pauses the passive regeneration timer while the player is actively mining. |
| `server.mining.speedScalingEnabled` | `true` | Changes block-breaking speed according to current Energy. |
| `server.mining.fullSpeedFromPercent` | `51` | Energy percentage at or above which mining uses normal vanilla speed. |
| `server.mining.reducedSpeedFromPercent` | `21` | Beginning of the middle mining-speed band. |
| `server.mining.reducedSpeedPercent` | `50` | Mining speed used in the middle Energy band. |
| `server.mining.criticalSpeedPercent` | `10` | Mining speed used below `reducedSpeedFromPercent`. |
| `server.mining.allowMiningAtZero` | `true` | Allows mining to continue at zero Energy using `criticalSpeedPercent`. |

The following relationship must remain valid:

```text
reducedSpeedFromPercent < fullSpeedFromPercent
```

---

# Hard Blocks

Hard blocks are primarily blocks assigned by Minecraft to pickaxe or axe mining.

Examples include:

- stone,
- deepslate,
- ores,
- metal blocks,
- logs,
- planks,
- similar substantial blocks.

Default configuration:

```json
"hardBlocks": {
  "blocksPerEnergy": 4,
  "slowToolMultiplier": 2,
  "wrongToolMultiplier": 20
}
```

| Setting | Default | Meaning |
|---|---:|---|
| `server.mining.hardBlocks.blocksPerEnergy` | `4` | Number of normally mined hard blocks corresponding to approximately 1 Energy. |
| `server.mining.hardBlocks.slowToolMultiplier` | `2` | Energy-work multiplier when the held tool is suitable but slow. |
| `server.mining.hardBlocks.wrongToolMultiplier` | `20` | Energy-work multiplier when the block is mined with an unsuitable tool or bare hands. |

### Example

With:

```text
blocksPerEnergy = 4
```

using an efficient tool gives a base cost of approximately:

```text
1 Energy / 4 blocks
```

Using a wrong tool multiplies the accumulated work by:

```text
20×
```

Hard blocks are therefore intentionally very expensive to mine incorrectly.

---

# Soft Blocks

Soft blocks include shovel and hoe work as well as many blocks that Minecraft considers reasonable natural hand-work.

Examples include:

- dirt,
- sand,
- gravel,
- clay,
- snow,
- leaves,
- wool,
- glass,
- many decorative blocks.

Default configuration:

```json
"softBlocks": {
  "blocksPerEnergy": 10,
  "slowToolMultiplier": 2,
  "wrongToolMultiplier": 10
}
```

| Setting | Default | Meaning |
|---|---:|---|
| `server.mining.softBlocks.blocksPerEnergy` | `10` | Number of normally mined soft blocks corresponding to approximately 1 Energy. |
| `server.mining.softBlocks.slowToolMultiplier` | `2` | Energy-work multiplier for slow soft-block work. |
| `server.mining.softBlocks.wrongToolMultiplier` | `10` | Energy-work multiplier when using a genuinely unsuitable tool on a tool-classified soft block. |

### Natural hand-work

Not every block requires a specialized Minecraft tool.

Untagged soft blocks can therefore be treated as **Natural Hand Work** instead of automatically receiving the wrong-tool penalty.

This prevents ordinary blocks intended to be broken by hand from becoming unnecessarily expensive.

---

# Tool classification

The Energy system distinguishes four mining situations:

| Type | Energy multiplier |
|---|---|
| **Fast** | `1×` |
| **Natural Hand Work** | `1×` |
| **Slow** | Profile `slowToolMultiplier` |
| **Wrong** | Profile `wrongToolMultiplier` |

A tool can also be considered effective when Minecraft reports a real destroy-speed advantage, allowing alternative tools and compatible modded tools to behave correctly.

---

# Mining speed scaling

With the default configuration:

| Energy | Mining speed |
|---|---:|
| **51–100%** | 100% |
| **21–50%** | 50% |
| **1–20%** | 10% |
| **0%** | 10% |

At zero Energy:

```json
"allowMiningAtZero": true
```

allows mining to continue.

Changing it to:

```json
"allowMiningAtZero": false
```

causes Energy-based mining speed to become zero when the player has no Energy.

> [!NOTE]
> This setting controls mining speed at zero Energy. Other Energy-based actions can still have their own affordability checks.

---

# Energy thresholds

```json
"thresholds": {
  "emptyPercent": 0,
  "exhaustedPercent": 20,
  "tiredPercent": 50
}
```

| Setting | Default | Meaning |
|---|---:|---|
| `server.thresholds.emptyPercent` | `0` | Percentage at or below which the player is considered Empty. |
| `server.thresholds.exhaustedPercent` | `20` | Percentage at or below which the player is considered Exhausted. |
| `server.thresholds.tiredPercent` | `50` | Percentage at or below which the player is considered Tired. |

The thresholds must satisfy:

```text
emptyPercent <= exhaustedPercent <= tiredPercent
```

Default states:

```text
51–100%  Normal
21–50%   Tired
1–20%    Exhausted
0%       Empty
```

---

# HUD thresholds

These settings control the visual state of the Energy HUD.

```json
"hudThresholds": {
  "greenFromPercent": 51,
  "yellowFromPercent": 35,
  "orangeFromPercent": 25,
  "blinkBelowPercent": 20
}
```

| Setting | Default | Meaning |
|---|---:|---|
| `server.hudThresholds.greenFromPercent` | `51` | Percentage from which the HUD uses the green state. |
| `server.hudThresholds.yellowFromPercent` | `35` | Percentage from which the HUD uses the yellow state. |
| `server.hudThresholds.orangeFromPercent` | `25` | Percentage from which the HUD uses the orange state. |
| `server.hudThresholds.blinkBelowPercent` | `20` | Percentage below which low-Energy warning blinking begins. |

These values affect HUD presentation and do not define the actual Energy states.

---

# Passive regeneration

```json
"regen": {
  "passiveRegenEnabled": true,
  "regenIntervalSeconds": 15
}
```

| Setting | Default | Meaning |
|---|---:|---|
| `server.regen.passiveRegenEnabled` | `true` | Enables passive Energy regeneration. |
| `server.regen.regenIntervalSeconds` | `15` | Number of seconds between regeneration intervals. |

The amount restored per interval is controlled by:

```text
server.core.energyPerSegment
```

With the defaults:

```text
+1 Energy every 15 seconds
```

When:

```json
"pausePassiveRegenWhileMining": true
```

active mining resets the regeneration timer.

This prevents very slow mining from restoring more Energy than the mining work consumes.

---

# Sleep

```json
"sleep": {
  "sleepRestoresFull": true
}
```

| Setting | Default | Meaning |
|---|---:|---|
| `server.sleep.sleepRestoresFull` | `true` | Fully restores Energy after sleeping. |

---

# Food Energy

Food can restore Energy in addition to Minecraft's normal hunger mechanics.

Default values:

```json
"food": {
  "fruitBase": 2,
  "vegetableBase": 2,
  "grainBase": 3,
  "meatBase": 4,
  "fishBase": 3,
  "mealBase": 6,
  "rawMultiplier": 0.6,
  "cookedMultiplier": 1.2,
  "processedMultiplier": 1.5,
  "specialMultiplier": 2.0,
  "dangerousEnergyPenalty": 4
}
```

## Base values

| Setting | Default | Meaning |
|---|---:|---|
| `server.food.fruitBase` | `2` | Base Energy for fruit. |
| `server.food.vegetableBase` | `2` | Base Energy for vegetables. |
| `server.food.grainBase` | `3` | Base Energy for grain-based food. |
| `server.food.meatBase` | `4` | Base Energy for meat. |
| `server.food.fishBase` | `3` | Base Energy for fish. |
| `server.food.mealBase` | `6` | Base Energy for meals and feast-type foods. |

## Food multipliers

| Setting | Default | Meaning |
|---|---:|---|
| `server.food.rawMultiplier` | `0.6` | Multiplier for raw meat. |
| `server.food.cookedMultiplier` | `1.2` | Multiplier for cooked food. |
| `server.food.processedMultiplier` | `1.5` | Multiplier for meal-type processed food. |
| `server.food.specialMultiplier` | `2.0` | Additional multiplier for feast-type special food. |
| `server.food.dangerousEnergyPenalty` | `4` | Energy removed by food tagged as causing food poisoning. |

When food does not belong to one of the recognized food categories, the system can derive its base Energy value from the item's vanilla nutrition value.

Crafting-related skill progression can also slightly improve normal food Energy recovery.

Dangerous food removes Energy and can apply a negative effect instead of restoring Energy.

---

# Energy Stabilizer

The Energy Stabilizer currently uses the internal configuration section:

```text
adrenalineShot
```

Default configuration:

```json
"adrenalineShot": {
  "immunitySeconds": 120
}
```

| Setting | Default | Meaning |
|---|---:|---|
| `server.adrenalineShot.immunitySeconds` | `120` | Duration of temporary Energy-consumption immunity. |

During this period, normal Energy costs are ignored.

Reaching Energy Collapse removes the immunity.

Death also removes active immunity.

---

# Energy Collapse

```json
"collapse": {
  "collapseDelayMs": 5000,
  "movementSpeedMultiplier": 0.5
}
```

| Setting | Default | Meaning |
|---|---:|---|
| `server.collapse.collapseDelayMs` | `5000` | Duration of the zero-Energy collapse state in milliseconds. |
| `server.collapse.movementSpeedMultiplier` | `0.5` | Walking-speed multiplier while Energy Collapse is active. |

Despite its legacy name, `collapseDelayMs` currently represents the **duration of the Energy Collapse**, not a delay before it starts.

With the default value:

```text
5000 ms = 5 seconds
```

and:

```text
movementSpeedMultiplier = 0.5
```

the player's movement speed is reduced to:

```text
50%
```

while collapsed.

After the collapse expires, the player automatically recovers to:

```text
1 Energy
```

and can begin normal recovery again.

> [!IMPORTANT]
> Energy Collapse is unrelated to the Cave Collapse system.

---

# Warning system

```json
"warnings": {
  "warningsEnabled": true,
  "warningCooldownMs": 1500
}
```

| Setting | Default | Meaning |
|---|---:|---|
| `server.warnings.warningsEnabled` | `true` | Enables Energy-state warning feedback. |
| `server.warnings.warningCooldownMs` | `1500` | Minimum time between warning activations. |

Warnings can include:

- HUD feedback,
- state message,
- warning sound.

---

# Client HUD

```json
"hud": {
  "energyHudEnabled": true,
  "showHudWhenFull": false,
  "numberEnergyFlashes": 10,
  "hudPosition": "LEFT_DOWN",
  "hudMargin": 6,
  "posIconHUD_Y": 15,
  "posTextHUD_Y": 40,
  "warningMessageTime": 60,
  "tiredWarningDurationMs": 3000,
  "exhaustedWarningDurationMs": 4000,
  "emptyWarningDurationMs": 5000
}
```

## General HUD settings

| Setting | Default | Meaning |
|---|---:|---|
| `client.hud.energyHudEnabled` | `true` | Enables the Energy HUD. |
| `client.hud.showHudWhenFull` | `false` | Keeps the Energy HUD visible even at full Energy. |
| `client.hud.numberEnergyFlashes` | `10` | Number of visual flashes used by Energy warning feedback. |
| `client.hud.hudPosition` | `LEFT_DOWN` | Default HUD position. |
| `client.hud.hudMargin` | `6` | Margin used when positioning the HUD. |
| `client.hud.posIconHUD_Y` | `15` | Vertical icon offset. |
| `client.hud.posTextHUD_Y` | `40` | Vertical text offset. |

Available HUD positions:

```text
LEFT_DOWN
RIGHT_DOWN
CENTER_DOWN
LEFT_UP
RIGHT_UP
CENTER_UP
```

The player can also change the HUD position with:

```text
/eroded icon <position>
```

---

# Warning durations

Energy-state warning duration is now configured separately for each state:

| Setting | Default | Meaning |
|---|---:|---|
| `client.hud.tiredWarningDurationMs` | `3000` | Tired warning duration — 3 seconds. |
| `client.hud.exhaustedWarningDurationMs` | `4000` | Exhausted warning duration — 4 seconds. |
| `client.hud.emptyWarningDurationMs` | `5000` | Empty warning duration — 5 seconds. |

This intentionally makes more serious Energy states remain visible longer.

### Legacy warning duration

```text
client.hud.warningMessageTime = 60
```

is retained for other non-state HUD messages.

The Tired, Exhausted and Empty warnings use their dedicated millisecond values instead.

---

# Recommended tuning

## Make mining less demanding

Increase:

```text
hardBlocks.blocksPerEnergy
softBlocks.blocksPerEnergy
```

For example:

```json
"hardBlocks": {
  "blocksPerEnergy": 6
}
```

means more hard blocks can be mined before one Energy is consumed.

---

## Make wrong tools less punishing

Decrease:

```text
hardBlocks.wrongToolMultiplier
softBlocks.wrongToolMultiplier
```

---

## Make low Energy less restrictive

Increase:

```text
reducedSpeedPercent
criticalSpeedPercent
```

Example:

```json
"reducedSpeedPercent": 70,
"criticalSpeedPercent": 25
```

---

## Allow faster recovery

Decrease:

```text
regenIntervalSeconds
```

or increase:

```text
energyPerSegment
```

> [!WARNING]
> `energyPerSegment` is also used by some Energy work costs, including anvil and smithing operations. Changing it has wider effects than changing only the regeneration interval.

---

## Prevent mining at zero Energy

Set:

```json
"allowMiningAtZero": false
```

When Energy-based mining speed scaling is active, mining speed becomes zero at 0 Energy.

---

# Validation

The current configuration system validates important Energy values during loading and `/eroded reload`.

Examples include:

- `maxEnergy` must be at least `1`,
- mining block counts must be at least `1`,
- tool multipliers must be at least `1`,
- Energy percentages must remain between `0` and `100`,
- `reducedSpeedFromPercent` must be lower than `fullSpeedFromPercent`,
- `movementSpeedMultiplier` must remain between `0.0` and `1.0`,
- Energy state thresholds must remain in the correct order.

Invalid configuration values are rejected rather than silently being activated.

---

> [!NOTE]
> Server settings control actual Energy gameplay.
>
> Client HUD settings control presentation and warning visibility.

See also:

- [[Energy & Stamina]]
- [[Combat & Movement Config]]
- [[Crafting & Quality Config]]