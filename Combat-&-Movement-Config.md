File:

```text
config/ErodedWorld/combat.json
```

---

## Global

| Setting | Default | Meaning |
|---|---:|---|
| `enabled` | `true` | Enables or disables the Combat & Movement system. |
| `debug` | `false` | Enables debug output for combat and movement behavior. Useful for testing, but should usually stay disabled on public servers. |

---

## Dodge

| Setting | Default | Meaning |
|---|---:|---|
| `dodge.enabled` | `true` | Enables or disables the dodge mechanic. |
| `dodge.cooldownTicks` | `60` | Cooldown between dodges, in ticks. `60` ticks = 3 seconds. |
| `dodge.energyCost` | `15` | Amount of energy consumed when the player performs a dodge. |
| `dodge.maxDistance` | `2.8` | Maximum distance the player can move during a dodge. |
| `dodge.stepSize` | `0.25` | Step size used when checking the dodge path. Smaller values make collision checking more precise. |
| `dodge.allowBackward` | `true` | Allows players to dodge backwards. |
| `dodge.allowSideways` | `true` | Allows players to dodge sideways. |

---

## Sprint

| Setting | Default | Meaning |
|---|---:|---|
| `sprint.enabled` | `true` | Enables or disables energy drain while sprinting. |
| `sprint.drainIntervalTicks` | `10` | How often sprinting consumes energy, in ticks. `10` ticks = 0.5 seconds. |
| `sprint.energyPerInterval` | `1` | Amount of energy consumed every sprint drain interval. |
| `sprint.minEnergyToSprint` | `2` | Minimum energy required before the player is allowed to sprint. |
| `sprint.stopSprintWhenEmpty` | `true` | Automatically stops sprinting when the player runs out of energy. |

---
> [!NOTE]
> Combat & Movement settings are connected to the Energy system.  
> Dodging and sprinting can consume energy, so aggressive movement becomes risky when the player is tired or exhausted.

---
> [!TIP]
> If movement feels too punishing, lower `dodge.energyCost`, increase `dodge.cooldownTicks`, or reduce `sprint.energyPerInterval`.
