File:

```text
config/ErodedWorld/energy.json
```

---

## Server

| Setting | Default | Meaning |
|---|---:|---|
| `enabled` | `true` | Enables the energy system. |
| `core.maxEnergy` | `100` | Maximum energy. |
| `core.energyPerSegment` | `1` | HUD / segment unit. |
| `core.blockWorkAtZero` | `true` | Blocks work at zero energy. |
| `core.miningCost` | `0.001` | Mining energy cost factor. |
| `regen.passiveRegenEnabled` | `true` | Enables passive regeneration. |
| `regen.regenIntervalSeconds` | `15` | Passive regen interval. |
| `sleep.sleepRestoresFull` | `true` | Sleeping restores full energy. |
| `fatigueWhenExhausted` | `true` | Applies fatigue when exhausted. |
| `adrenalineShot.immunitySeconds` | `120` | Energy Stabilizer immunity duration. |

---

## Food recovery

| Setting | Default | Meaning |
|---|---:|---|
| `food.fruitBase` | `2` | Base energy restored by fruit-type food. |
| `food.vegetableBase` | `2` | Base energy restored by vegetable-type food. |
| `food.grainBase` | `3` | Base energy restored by grain or bread-like food. |
| `food.meatBase` | `4` | Base energy restored by meat-type food. |
| `food.fishBase` | `3` | Base energy restored by fish-type food. |
| `food.mealBase` | `6` | Base energy restored by full meal-type food. |
| `food.rawMultiplier` | `0.6` | Multiplier applied to raw or uncooked food. |
| `food.cookedMultiplier` | `1.2` | Multiplier applied to cooked food. |
| `food.processedMultiplier` | `1.5` | Multiplier applied to processed or prepared food. |
| `food.specialMultiplier` | `2.0` | Multiplier applied to special, rare, or high-value food. |
| `food.dangerousEnergyPenalty` | `4` | Energy penalty applied when consuming dangerous or harmful food. |

---

## Thresholds

| Setting | Default | Meaning |
|---|---:|---|
| `thresholds.emptyPercent` | `1` | Energy percentage at or below which the player is considered empty. |
| `thresholds.exhaustedPercent` | `25` | Energy percentage at or below which the player becomes exhausted. |
| `thresholds.tiredPercent` | `51` | Energy percentage at or below which the player becomes tired. |
| `hudThresholds.greenFromPercent` | `51` | HUD becomes green from this energy percentage and above. |
| `hudThresholds.yellowFromPercent` | `35` | HUD becomes yellow from this energy percentage and above. |
| `hudThresholds.orangeFromPercent` | `25` | HUD becomes orange from this energy percentage and above. |
| `hudThresholds.blinkBelowPercent` | `20` | HUD starts blinking below this energy percentage. |

---

## Client HUD

| Setting | Default | Meaning |
|---|---:|---|
| `client.hud.energyHudEnabled` | `true` | Enables or disables the client-side Energy HUD. |
| `client.hud.showHudWhenFull` | `false` | If enabled, the Energy HUD remains visible even when energy is full. |
| `client.hud.numberEnergyFlashes` | `10` | Number of warning flashes shown when energy changes or becomes low. |
| `client.hud.hudPosition` | `LEFT_DOWN` | Default position of the Energy HUD on the screen. |
| `client.hud.hudMargin` | `6` | Screen margin used when placing the Energy HUD. |
| `client.hud.posIconHUD_Y` | `15` | Vertical offset for the HUD icon. |
| `client.hud.posTextHUD_Y` | `40` | Vertical offset for the HUD text. |
| `client.hud.warningMessageTime` | `60` | Duration of energy warning messages, in ticks. `20` ticks = 1 second. |

---
> [!NOTE]
> Server settings control real gameplay behavior such as energy limits, regeneration, fatigue, mining cost, and food recovery.  
> Client HUD settings only affect how energy is displayed on the player's screen.

---
> [!TIP]
> If energy feels too punishing, increase food recovery values, lower `core.miningCost`, or reduce the duration of exhaustion-related penalties.
