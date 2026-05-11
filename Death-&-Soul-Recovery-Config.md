File:

```text
config/ErodedWorld/death.json
```

---

## Compass

| Setting | Default | Meaning |
|---|---:|---|
| `compass.heartbeat.minInterval` | `40` | Minimum interval between Death Compass heartbeat pulses, in ticks. `40` ticks = 2 seconds. |
| `compass.heartbeat.maxInterval` | `120` | Maximum interval between Death Compass heartbeat pulses, in ticks. `120` ticks = 6 seconds. |
| `compass.heartbeat.dropCleanupRadius` | `2.5` | Radius around the death location used to detect when the player is close enough for compass/drop cleanup logic. |
| `compass.stress.minDistance` | `8.0` | Distance at which compass stress is considered very high because the player is close to the death location. |
| `compass.stress.maxDistance` | `128.0` | Distance at which compass stress is considered low because the player is far from the death location. |
| `compass.client.heartbeatCooldown` | `100` | Client-side cooldown for compass heartbeat effects, in ticks. `100` ticks = 5 seconds. |

---

## Chest

| Setting | Default | Meaning |
|---|---:|---|
| `chest.protectionTicks` | `6000` | Base protection time for a Death Ender Chest, in ticks. `6000` ticks = 5 minutes. |

---

## Hologram

| Setting | Default | Meaning |
|---|---:|---|
| `hologram.rotationSpeed` | `3.0` | Controls how fast the death chest hologram or visual marker rotates. |
| `hologram.bobbingSpeed` | `0.1` | Controls how quickly the hologram moves up and down. |
| `hologram.bobbingAmplitude` | `0.05` | Controls how far the hologram moves up and down while bobbing. |

---

## Protection scaling

| Setting | Default | Meaning |
|---|---:|---|
| `protection.distanceBased` | `true` | Enables distance-based protection time for Death Ender Chests. |
| `protection.minMinutes` | `3` | Minimum protection duration in minutes. |
| `protection.maxMinutes` | `20` | Maximum protection duration in minutes. |
| `protection.minutesPerBlock` | `0.01` | Additional protection time added per block of distance from the respawn point. |
| `protection.useSpawnIfNoBed` | `true` | Uses world spawn as the reference point if the player has no valid bed or respawn anchor. |

---
> [!NOTE]
> Death system settings control how long Death Ender Chests remain protected, how the Death Compass behaves, and how visual recovery markers are displayed.

---
> [!TIP]
> If players often cannot recover their items in time, increase `protection.maxMinutes`, `protection.minMinutes`, or `chest.protectionTicks`.
