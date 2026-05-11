# Energy & Stamina

Energy is the main resource that limits what the player can safely do.

---

## What consumes energy

Depending on configuration and enabled modules, energy can be consumed by:

- sprinting,
- dodging,
- mining,
- crafting,
- other survival actions integrated by the mod.

The server is authoritative. The client HUD displays synchronized energy data, but the server decides whether energy checks pass.

---

## Energy states

| State | Meaning |
|---|---|
| Normal | Safe energy level. |
| Tired | Warning range. Slow down and recover. |
| Exhausted | Sprinting can be blocked and fatigue can apply. |
| Empty | The player may collapse or be blocked from work. |

Default thresholds are configured in `energy.json`:

- `emptyPercent`: `1`
- `exhaustedPercent`: `25`
- `tiredPercent`: `51`

---

## Recovery

Energy can recover through configured passive regeneration, sleep and food-based recovery. Food categories include fruit, vegetables, grains, meat, fish, meals and special food multipliers.

The **Energy Drink** item fully restores energy, but it cannot be consumed if energy is already full.

---

## Energy Stabilizer

The item named **Energy Stabilizer** uses the internal id `eroded:adrenaline_shot`. When consumed, it temporarily locks energy behavior through an immunity window.

Default duration:

```json
"immunitySeconds": 120
```

This is designed as an emergency item, not a permanent solution.

---

## HUD

The energy HUD can be moved with:

```mcfunction
/eroded icon <position>
```

Common positions:

- `left_down`
- `right_down`
- `center_down`
- `left_up`
- `right_up`
- `center_up`

See [Energy & Stamina Config](Energy-&-Stamina-Config).
