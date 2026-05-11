# Energy & Stamina Config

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

| Setting | Default |
|---|---:|
| `food.fruitBase` | `2` |
| `food.vegetableBase` | `2` |
| `food.grainBase` | `3` |
| `food.meatBase` | `4` |
| `food.fishBase` | `3` |
| `food.mealBase` | `6` |
| `food.rawMultiplier` | `0.6` |
| `food.cookedMultiplier` | `1.2` |
| `food.processedMultiplier` | `1.5` |
| `food.specialMultiplier` | `2.0` |
| `food.dangerousEnergyPenalty` | `4` |

---

## Thresholds

| Setting | Default |
|---|---:|
| `thresholds.emptyPercent` | `1` |
| `thresholds.exhaustedPercent` | `25` |
| `thresholds.tiredPercent` | `51` |
| `hudThresholds.greenFromPercent` | `51` |
| `hudThresholds.yellowFromPercent` | `35` |
| `hudThresholds.orangeFromPercent` | `25` |
| `hudThresholds.blinkBelowPercent` | `20` |

---

## Client HUD

| Setting | Default |
|---|---:|
| `client.hud.energyHudEnabled` | `true` |
| `client.hud.showHudWhenFull` | `false` |
| `client.hud.numberEnergyFlashes` | `10` |
| `client.hud.hudPosition` | `LEFT_DOWN` |
| `client.hud.hudMargin` | `6` |
| `client.hud.posIconHUD_Y` | `15` |
| `client.hud.posTextHUD_Y` | `40` |
| `client.hud.warningMessageTime` | `60` |
