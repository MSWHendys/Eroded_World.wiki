# energy.json

File:

```text
config/ErodedWorld/energy.json
```

---

## Server: global

| Setting | Default | Meaning |
|---|---:|---|
| `server.enabled` | `true` | Enables or disables the server-side Energy system. |
| `server.fatigueWhenExhausted` | `true` | Applies fatigue effects when the player becomes exhausted. |

---

## Server: core

| Setting | Default | Meaning |
|---|---:|---|
| `server.core.maxEnergy` | `100` | Maximum amount of energy a player can have. |
| `server.core.energyPerSegment` | `1` | Amount of energy represented by one HUD segment or internal display unit. |
| `server.core.blockWorkAtZero` | `true` | Blocks selected work-related actions when the player reaches zero energy. |
| `server.core.miningCost` | `0.001` | Energy cost applied while mining. |

---

## Server: energy thresholds

| Setting | Default | Meaning |
|---|---:|---|
| `server.thresholds.emptyPercent` | `1.0` | Energy percentage at or below which the player is considered empty. |
| `server.thresholds.exhaustedPercent` | `25.0` | Energy percentage at or below which the player is considered exhausted. |
| `server.thresholds.tiredPercent` | `51.0` | Energy percentage at or below which the player is considered tired. |

---

## Server: HUD thresholds

| Setting | Default | Meaning |
|---|---:|---|
| `server.hudThresholds.greenFromPercent` | `51.0` | Energy percentage from which the HUD uses the green state. |
| `server.hudThresholds.yellowFromPercent` | `35.0` | Energy percentage from which the HUD uses the yellow state. |
| `server.hudThresholds.orangeFromPercent` | `25.0` | Energy percentage from which the HUD uses the orange state. |
| `server.hudThresholds.blinkBelowPercent` | `20.0` | Energy percentage below which the HUD starts blinking. |

---

## Server: regeneration and sleep

| Setting | Default | Meaning |
|---|---:|---|
| `server.regen.passiveRegenEnabled` | `true` | Enables passive energy regeneration. |
| `server.regen.regenIntervalSeconds` | `15` | Interval in seconds between passive energy regeneration ticks. |
| `server.sleep.sleepRestoresFull` | `true` | Restores energy to full when the player sleeps. |

---

## Server: food energy

| Setting | Default | Meaning |
|---|---:|---|
| `server.food.fruitBase` | `2` | Base energy value for fruit-type foods. |
| `server.food.vegetableBase` | `2` | Base energy value for vegetable-type foods. |
| `server.food.grainBase` | `3` | Base energy value for grain-type foods. |
| `server.food.meatBase` | `4` | Base energy value for meat-type foods. |
| `server.food.fishBase` | `3` | Base energy value for fish-type foods. |
| `server.food.mealBase` | `6` | Base energy value for complete meal-type foods. |
| `server.food.rawMultiplier` | `0.6` | Energy multiplier applied to raw food. |
| `server.food.cookedMultiplier` | `1.2` | Energy multiplier applied to cooked food. |
| `server.food.processedMultiplier` | `1.5` | Energy multiplier applied to processed food. |
| `server.food.specialMultiplier` | `2.0` | Energy multiplier applied to special food. |
| `server.food.dangerousEnergyPenalty` | `4` | Energy penalty applied to dangerous or harmful food. |

---

## Server: adrenaline shot

| Setting | Default | Meaning |
|---|---:|---|
| `server.adrenalineShot.immunitySeconds` | `120` | Duration of adrenaline shot immunity in seconds. |

---

## Server: collapse and warnings

| Setting | Default | Meaning |
|---|---:|---|
| `server.collapse.collapseDelayMs` | `5000` | Delay in milliseconds before collapse behavior is triggered after energy depletion. |
| `server.warnings.warningsEnabled` | `true` | Enables energy warning messages. |
| `server.warnings.warningCooldownMs` | `1500` | Cooldown in milliseconds between energy warning messages. |

---

## Client: HUD

| Setting | Default | Meaning |
|---|---:|---|
| `client.hud.energyHudEnabled` | `true` | Enables or disables the Energy HUD. |
| `client.hud.showHudWhenFull` | `false` | Shows the Energy HUD even when energy is full. |
| `client.hud.numberEnergyFlashes` | `10` | Number of visual flashes used for energy warning feedback. |
| `client.hud.hudPosition` | `LEFT_DOWN` | Position of the Energy HUD on the screen. |
| `client.hud.hudMargin` | `6` | Margin between the Energy HUD and the screen edge. |
| `client.hud.posIconHUD_Y` | `15` | Vertical offset of the HUD icon. |
| `client.hud.posTextHUD_Y` | `40` | Vertical offset of the HUD text. |
| `client.hud.warningMessageTime` | `60` | Duration of energy warning messages in ticks. 20 ticks = 1 second. |

---
> [!NOTE]
> Server settings control real gameplay behavior such as energy limits, regeneration, fatigue, mining cost, and food recovery.  
> Client HUD settings only affect how energy is displayed on the player's screen.

---
> [!TIP]
> If energy feels too punishing, increase food recovery values, lower `core.miningCost`, or reduce the duration of exhaustion-related penalties.
