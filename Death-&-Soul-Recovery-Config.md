# death.json

File:

```text
config/ErodedWorld/death.json
```

---

## Death chest

| Setting | Default | Meaning |
|---|---:|---|
| `chest.protectionTicks` | `6000` | Duration of death chest protection in ticks. 20 ticks = 1 second. |

---

## Death protection timing

| Setting | Default | Meaning |
|---|---:|---|
| `protection.distanceBased` | `true` | Enables distance-based death chest protection time. |
| `protection.minMinutes` | `3` | Minimum protection time in minutes. |
| `protection.maxMinutes` | `20` | Maximum protection time in minutes. |
| `protection.minutesPerBlock` | `0.01` | Additional protection time added per block of distance. |
| `protection.useSpawnIfNoBed` | `true` | Uses world spawn as the fallback position if the player has no bed. |

---

## Respawn protection

| Setting | Default | Meaning |
|---|---:|---|
| `respawnProtection.enabled` | `true` | Enables temporary player protection after respawn. |
| `respawnProtection.durationTicks` | `600` | Duration of respawn protection in ticks. 20 ticks = 1 second. |
| `respawnProtection.clearTargetRadius` | `12.0` | Radius in blocks where nearby mobs may lose the respawned player as a target. |
| `respawnProtection.preventDamage` | `true` | Prevents damage to the player while respawn protection is active. |
| `respawnProtection.clearMobTargets` | `true` | Clears nearby mob targets after the player respawns. |
| `respawnProtection.cancelOnAttack` | `true` | Cancels respawn protection if the player attacks. |
| `respawnProtection.showMessage` | `true` | Shows a message when respawn protection is applied. |

---

## Compass: heartbeat

| Setting | Default | Meaning |
|---|---:|---|
| `compass.heartbeat.minInterval` | `40` | Minimum interval between death compass heartbeat pulses. |
| `compass.heartbeat.maxInterval` | `120` | Maximum interval between death compass heartbeat pulses. |
| `compass.heartbeat.dropCleanupRadius` | `2.5` | Radius used to clean up duplicate or dropped death compasses. |

---

## Compass: stress

| Setting | Default | Meaning |
|---|---:|---|
| `compass.stress.minDistance` | `8.0` | Distance where compass stress is strongest. |
| `compass.stress.maxDistance` | `128.0` | Distance where compass stress is weakest. |

---

## Compass: darkness break

| Setting | Default | Meaning |
|---|---:|---|
| `compass.darknessBreak.enabled` | `true` | Enables the death compass ability to temporarily reduce darkness. |
| `compass.darknessBreak.durationTicks` | `160` | Duration of the darkness break effect in ticks. 20 ticks = 1 second. |
| `compass.darknessBreak.cooldownTicks` | `600` | Cooldown between darkness break activations in ticks. |
| `compass.darknessBreak.maxDarkness` | `0.25` | Maximum darkness strength allowed while the effect is active. |
| `compass.darknessBreak.requireValidTarget` | `true` | Requires a valid death target before the darkness break effect can activate. |

---

## Compass weapon

| Setting | Default | Meaning |
|---|---:|---|
| `compassWeapon.enabled` | `true` | Enables using the death compass as a weapon. |
| `compassWeapon.damage` | `8.0` | Damage dealt by the death compass. |
| `compassWeapon.cooldownTicks` | `13` | Attack cooldown for the death compass in ticks. |
| `compassWeapon.damageHostileMobs` | `true` | Allows the compass weapon to damage hostile mobs. |
| `compassWeapon.damagePlayers` | `true` | Allows the compass weapon to damage players. |
| `compassWeapon.damageOtherLivingEntities` | `false` | Allows the compass weapon to damage other living entities. |
| `compassWeapon.requireActiveDeathMemory` | `true` | Requires an active death memory before the compass can be used as a weapon. |

---

## Hologram

| Setting | Default | Meaning |
|---|---:|---|
| `hologram.rotationSpeed` | `3.0` | Rotation speed of the death hologram. |
| `hologram.bobbingSpeed` | `0.1` | Bobbing speed of the death hologram. |
| `hologram.bobbingAmplitude` | `0.05` | Vertical bobbing amplitude of the death hologram. |

---
> [!NOTE]
> Death system settings control how long Death Ender Chests remain protected, how the Death Compass behaves, and how visual recovery markers are displayed.

---
> [!TIP]
> If players often cannot recover their items in time, increase `protection.maxMinutes`, `protection.minMinutes`, or `chest.protectionTicks`.
