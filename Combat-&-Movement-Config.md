# combat.json

File:

```text
config/ErodedWorld/combat.json
```

---

## Global

| Setting | Default | Meaning |
|---|---:|---|
| `enabled` | `true` | Enables or disables the entire Combat system. |
| `debug` | `false` | Enables debug output for combat-related systems. Usually used only for testing or development. |

---

## Sprint

| Setting | Default | Meaning |
|---|---:|---|
| `sprint.enabled` | `true` | Enables or disables energy drain while sprinting. |
| `sprint.drainIntervalTicks` | `10` | How often sprinting drains energy. Minecraft runs at 20 ticks per second, so `10` ticks equals 0.5 seconds. |
| `sprint.energyPerInterval` | `1` | Amount of energy drained each sprint interval. |
| `sprint.minEnergyToSprint` | `2` | Minimum energy required to start or continue sprinting. |
| `sprint.stopSprintWhenEmpty` | `true` | If enabled, sprinting automatically stops when the player runs out of energy. |

---

## Dodge

| Setting | Default | Meaning |
|---|---:|---|
| `dodge.enabled` | `true` | Enables or disables the custom dodge mechanic. |
| `dodge.cooldownTicks` | `60` | Cooldown between dodges. Minecraft runs at 20 ticks per second, so `60` ticks equals 3 seconds. |
| `dodge.energyCost` | `15` | Energy cost of one dodge. |
| `dodge.maxDistance` | `2.8` | Maximum dodge distance in blocks. |
| `dodge.stepSize` | `0.25` | Step size used when searching for a safe dodge position. Smaller values are more precise. |
| `dodge.allowBackward` | `true` | Allows the player to dodge backward. |
| `dodge.allowSideways` | `true` | Allows the player to dodge sideways. |

---
> [!NOTE]
> Combat & Movement settings are connected to the Energy system.  
> Dodging and sprinting can consume energy, so aggressive movement becomes risky when the player is tired or exhausted.

---
> [!TIP]
> If movement feels too punishing, lower `dodge.energyCost`, increase `dodge.cooldownTicks`, or reduce `sprint.energyPerInterval`.
