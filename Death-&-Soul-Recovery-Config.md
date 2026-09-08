# death.json

Configuration file:

```text
config/ErodedWorld/death.json
```

This file controls the configurable parts of Eroded World's Death & Soul Recovery system:

- Death Chest protection time
- distance-based recovery timing
- Respawn Protection
- Return Compass heartbeat and stress
- Darkness Break
- Return Compass weapon behavior
- Death hologram movement

For gameplay behavior, see:

[[Death System]]

---

# Important Non-Configurable Death Values

Several current Death System behaviors are **not** configured in `death.json`.

They are currently hard-coded:

```text
Energy after normal death: 55% of maximum
Post-death Slowness: Slowness I for 60 seconds
Death Chest recovery inventory: 6 × 9 slots
```

Changing `death.json` does not change these values.

Post-death Energy still respects whether the main Energy system is enabled.

See:

[[Energy & Stamina]]

---

# Death Chest

Default:

```json
"chest": {
  "protectionTicks": 6000
}
```

| Setting | Default | Meaning |
|---|---:|---|
| `chest.protectionTicks` | `6000` | Fixed Death Chest protection duration used when distance-based protection is disabled. |

---

# chest.protectionTicks

Default:

```text
6000 ticks
```

At 20 ticks per second:

```text
6000 ticks = 300 seconds = 5 minutes
```

> [!IMPORTANT]
> `chest.protectionTicks` is used only when:
>
> ```json
> "protection": {
>   "distanceBased": false
> }
> ```
>
> With the default:
>
> ```json
> "distanceBased": true
> ```
>
> this value does **not** determine the Death Chest recovery time.

The fixed duration is converted internally using:

```text
protectionTicks × 50 ms
```

---

# Distance-Based Protection

Default:

```json
"protection": {
  "distanceBased": true,
  "minMinutes": 3,
  "maxMinutes": 20,
  "minutesPerBlock": 0.01,
  "useSpawnIfNoBed": true
}
```

| Setting | Default | Meaning |
|---|---:|---|
| `protection.distanceBased` | `true` | Uses distance from the Death Chest to the player's valid respawn location to calculate recovery time. |
| `protection.minMinutes` | `3` | Base/minimum recovery time in minutes. |
| `protection.maxMinutes` | `20` | Maximum distance-based recovery time in minutes. |
| `protection.minutesPerBlock` | `0.01` | Additional minutes added for every block of distance. |
| `protection.useSpawnIfNoBed` | `true` | Uses the shared spawn of the current death dimension when no valid same-dimension respawn point is available. |

---

# Protection Formula

With distance-based protection enabled:

```text
Protection Minutes =
minMinutes
+ Distance × minutesPerBlock
```

The result is capped at:

```text
maxMinutes
```

With defaults:

```text
3 + Distance × 0.01
```

up to:

```text
20 minutes
```

---

## Examples

### 100 blocks away

```text
3 + (100 × 0.01)
= 4 minutes
```

### 500 blocks away

```text
3 + (500 × 0.01)
= 8 minutes
```

### 2000 blocks away

```text
3 + (2000 × 0.01)
= 23 minutes
```

but the configured maximum applies:

```text
20 minutes
```

---

# Which Position Is Used?

The distance is measured from the **actual Death Chest position**.

This can differ slightly from the exact death block because the system can:

- search downward when the player dies in air
- move the chest to a nearby free position when another active Death Chest already occupies the preferred location

The other endpoint is the player's respawn position.

---

# Bed / Respawn Dimension

The player's configured respawn position is used only when it belongs to the **same dimension** as the Death Chest.

If no same-dimension respawn location is available and:

```json
"useSpawnIfNoBed": true
```

the system falls back to:

```text
the shared spawn of the Death Chest's current world/dimension
```

If fallback is disabled and no valid respawn point exists, the Death Chest receives:

```text
minMinutes
```

of recovery time.

---

# Protection Uses Real Time

After the duration is calculated, Eroded World stores an absolute wall-clock expiry timestamp.

This means Death Chest recovery time is based on:

```text
System.currentTimeMillis()
```

rather than only Minecraft world ticks.

The expiry therefore survives normal server restarts.

---

# Unloaded Chunks

Expiry does not force-load distant chunks.

If a Death Chest expires while its chunk is unloaded:

- its persistent record is kept
- the physical chest is not remotely removed
- cleanup waits until the chunk is loaded again

This avoids leaving a physical orphan Death Chest with no persistent owner/item data.

---

# Open Death Chests

A Death Chest is not expired while its recovery interface is actively open.

Cleanup waits until the active recovery session is resolved.

---

# Respawn Protection

Default:

```json
"respawnProtection": {
  "enabled": true,
  "durationTicks": 600,
  "clearTargetRadius": 12.0,
  "preventDamage": true,
  "clearMobTargets": true,
  "cancelOnAttack": true,
  "showMessage": true
}
```

| Setting | Default | Meaning |
|---|---:|---|
| `respawnProtection.enabled` | `true` | Enables temporary protection after a normal death respawn. |
| `respawnProtection.durationTicks` | `600` | Configured protection duration. |
| `respawnProtection.clearTargetRadius` | `12.0` | Radius used to clear hostile mob targets aimed at the protected player. |
| `respawnProtection.preventDamage` | `true` | Makes the active Respawn Protection reject incoming damage through the protection hook. |
| `respawnProtection.clearMobTargets` | `true` | Clears nearby hostile mobs that currently target the protected player. |
| `respawnProtection.cancelOnAttack` | `true` | Ends protection when the player attempts an entity attack. |
| `respawnProtection.showMessage` | `true` | Shows start, expiry and attack-cancel messages. |

---

# durationTicks

Default:

```text
600 ticks = 30 seconds
```

Validation allows:

```text
0+
```

but the runtime uses:

```text
max(1, durationTicks)
```

So:

```json
"durationTicks": 0
```

does **not** disable Respawn Protection.

It produces an effective duration of at least:

```text
1 server tick
```

To disable the system, use:

```json
"enabled": false
```

---

# clearTargetRadius

Default:

```text
12 blocks
```

Validated range:

```text
0.0–128.0
```

The runtime currently uses:

```text
max(1.0, clearTargetRadius)
```

So a configured value below `1.0` still behaves as approximately:

```text
1 block
```

when mob targets are cleared.

---

# Mob Target Clearing

When:

```json
"clearMobTargets": true
```

Eroded World clears nearby hostile `Monster` targets:

- immediately when Respawn Protection starts
- repeatedly while protection remains active

The repeated cleanup runs approximately every:

```text
5 server ticks
```

for mobs that are alive and currently target the protected player.

Their navigation is also stopped.

---

# preventDamage

Default:

```json
"preventDamage": true
```

This controls incoming damage prevention while Respawn Protection is active.

Turning it off does **not** automatically disable:

- target clearing
- attack cancellation
- protection messages

Those are controlled independently.

---

# cancelOnAttack

Default:

```json
"cancelOnAttack": true
```

If the protected player attempts to attack an entity:

1. Respawn Protection ends immediately
2. the triggering attack is rejected
3. the cancellation message is shown if `showMessage` is enabled

This prevents the player from using temporary invulnerability offensively.

If set to:

```json
"cancelOnAttack": false
```

attacking no longer ends protection through this handler.

---

# showMessage

Default:

```json
"showMessage": true
```

Controls action-bar style messages for:

- protection started
- protection expired
- protection cancelled by attack

It does not control Death Chest hologram text.

---

# Respawn Protection Is Runtime State

Respawn Protection is held in runtime memory.

If the protected player disappears from the online player list, their active protection entry is removed.

It is not persisted like a Death Chest.

---

# Return Compass

The Return Compass configuration is divided into:

- heartbeat
- stress
- Darkness Break

Default:

```json
"compass": {
  "heartbeat": {
    "minInterval": 40,
    "maxInterval": 120,
    "dropCleanupRadius": 2.5
  },
  "stress": {
    "minDistance": 8.0,
    "maxDistance": 128.0
  },
  "darknessBreak": {
    "enabled": true,
    "durationTicks": 160,
    "cooldownTicks": 600,
    "maxDarkness": 0.25,
    "requireValidTarget": true
  }
}
```

---

# Compass Stress

Default:

```json
"stress": {
  "minDistance": 8.0,
  "maxDistance": 128.0
}
```

| Setting | Default | Meaning |
|---|---:|---|
| `compass.stress.minDistance` | `8.0` | Distance at or below which Return Compass stress is maximum. |
| `compass.stress.maxDistance` | `128.0` | Distance at or above which Return Compass stress becomes zero. |

---

## Stress Calculation

Current behavior:

```text
Distance <= minDistance
→ Stress = 1.0
```

```text
Distance >= maxDistance
→ Stress = 0.0
```

Between the two distances, stress decreases linearly.

Example with defaults:

```text
8 blocks or less   → maximum stress
128 blocks or more → no stress
```

If no usable distance exists, stress resolves to zero.

---

# Compass Heartbeat

Default:

```json
"heartbeat": {
  "minInterval": 40,
  "maxInterval": 120,
  "dropCleanupRadius": 2.5
}
```

| Setting | Default | Meaning |
|---|---:|---|
| `compass.heartbeat.minInterval` | `40` | Heartbeat interval at maximum Return Compass stress. |
| `compass.heartbeat.maxInterval` | `120` | Heartbeat interval near zero stress. |
| `compass.heartbeat.dropCleanupRadius` | `2.5` | Radius used after player death to remove dropped Return Compass item entities near the dead player. |

---

# Heartbeat Interval

The Return Compass heartbeat interpolates between:

```text
maxInterval
```

and:

```text
minInterval
```

according to the current compass stress.

With defaults:

```text
Closest active target → 40 ticks ≈ 2 seconds
Farther away          → up to 120 ticks ≈ 6 seconds
```

The heartbeat stops when stress is approximately:

```text
0.05 or lower
```

---

# dropCleanupRadius

Default:

```text
2.5 blocks
```

Despite being stored under:

```text
compass.heartbeat
```

this value is **not a heartbeat distance**.

It is used after a player dies to search for dropped Return Compass item entities near the death position.

Matching compass drops inside this radius are deleted.

This helps prevent obsolete Return Compasses from remaining on the ground after a new death.

It does not control:

- inventory duplicate cleanup
- Death Chest search radius
- heartbeat sound range

Validated range:

```text
0.0–128.0
```

---

# Darkness Break

Default:

```json
"darknessBreak": {
  "enabled": true,
  "durationTicks": 160,
  "cooldownTicks": 600,
  "maxDarkness": 0.25,
  "requireValidTarget": true
}
```

| Setting | Default | Meaning |
|---|---:|---|
| `compass.darknessBreak.enabled` | `true` | Enables Sneak + Use Darkness Break. |
| `compass.darknessBreak.durationTicks` | `160` | Duration sent to the client for one Darkness Break activation. |
| `compass.darknessBreak.cooldownTicks` | `600` | Cooldown between successful activations. |
| `compass.darknessBreak.maxDarkness` | `0.25` | Maximum visual Darkness intensity allowed during the active effect. |
| `compass.darknessBreak.requireValidTarget` | `true` | Requires a current non-expired Death Memory to activate the ability. |

Use:

```text
Sneak + Right Click Return Compass
```

to activate the effect.

---

# Darkness Break Duration

Default:

```text
160 ticks = 8 seconds
```

Validation allows:

```text
0+
```

but runtime uses:

```text
max(1, durationTicks)
```

Therefore:

```json
"durationTicks": 0
```

still creates a one-client-tick Darkness Break packet.

Disable the ability with:

```json
"enabled": false
```

instead.

---

# Darkness Break Cooldown

Default:

```text
600 ticks = 30 seconds
```

Runtime accepts:

```text
0
```

as a true zero cooldown.

The cooldown is stored in server runtime memory by player UUID.

It is not a persistent Death Chest field.

---

# maxDarkness

Default:

```json
"maxDarkness": 0.25
```

Range:

```text
0.0–1.0
```

During Darkness Break, the client clamps supported visual Darkness values to this maximum.

Examples:

```text
0.0  = strongest possible visual suppression
0.25 = default
1.0  = effectively no visual Darkness reduction
```

This does not create actual Minecraft block light.

---

# requireValidTarget

Default:

```json
"requireValidTarget": true
```

When enabled, Darkness Break requires a current Death Memory that has not expired.

When disabled, the ability can be activated without a valid Death Chest target as long as the player has the Return Compass and the ability itself is enabled.

---

# Compass Weapon

Default:

```json
"compassWeapon": {
  "enabled": true,
  "damage": 8.0,
  "cooldownTicks": 13,
  "damageHostileMobs": true,
  "damagePlayers": true,
  "damageOtherLivingEntities": false,
  "requireActiveDeathMemory": true
}
```

| Setting | Default | Meaning |
|---|---:|---|
| `compassWeapon.enabled` | `true` | Enables Return Compass combat handling. |
| `compassWeapon.damage` | `8.0` | Damage dealt by a successful compass attack. |
| `compassWeapon.cooldownTicks` | `13` | Item cooldown after a successful compass attack. |
| `compassWeapon.damageHostileMobs` | `true` | Allows damage to hostile `Monster` entities. |
| `compassWeapon.damagePlayers` | `true` | Allows damage to Player entities. |
| `compassWeapon.damageOtherLivingEntities` | `false` | Allows damage to other LivingEntity targets. |
| `compassWeapon.requireActiveDeathMemory` | `true` | Requires a current unresolved, non-expired Death Memory before special weapon handling is allowed. |

---

# Compass Weapon Damage

Default:

```text
8 damage
```

Minecraft uses:

```text
2 damage = 1 heart
```

so the default corresponds to:

```text
4 hearts
```

The attack uses a normal player-attack DamageSource.

Armor, immunity and other Minecraft damage rules can still affect whether the target actually takes damage.

---

# Compass Weapon Cooldown

Default:

```text
13 ticks
```

or approximately:

```text
0.65 seconds
```

Validation allows:

```text
0+
```

but after a successful hit the runtime applies:

```text
max(1, cooldownTicks)
```

So:

```json
"cooldownTicks": 0
```

still results in at least:

```text
1 tick
```

of item cooldown.

---

# Target Categories

The categories are checked separately.

## Hostile mobs

Controlled by:

```json
"damageHostileMobs": true
```

Applies to:

```text
Monster
```

entities.

---

## Players

Controlled by:

```json
"damagePlayers": true
```

This allows the special Return Compass damage handler to target players.

Normal server PvP/damage rules can still affect the final damage result.

---

## Other living entities

Controlled by:

```json
"damageOtherLivingEntities": false
```

This includes living entities that are neither Players nor hostile `Monster` entities.

With the default setting, passive mobs are not valid compass-weapon targets.

---

# requireActiveDeathMemory

Default:

```json
"requireActiveDeathMemory": true
```

The required Death Memory must be:

- present
- not expired
- not resolved

If this condition is not met, the special compass weapon handler passes the attack back to normal item behavior.

---

# Multiple Death Chests

The weapon and Darkness Break use the currently active runtime Death Memory.

When multiple active Death Chests exist, Eroded World chooses one active memory according to its Death Memory selection logic.

The current value calculation is based on:

```text
total stored item count
```

not rarity.

This selection behavior is not configurable in `death.json`.

---

# Hologram

Default:

```json
"hologram": {
  "rotationSpeed": 3.0,
  "bobbingSpeed": 0.1,
  "bobbingAmplitude": 0.05
}
```

| Setting | Default | Meaning |
|---|---:|---|
| `hologram.rotationSpeed` | `3.0` | Rotation added per server tick to the hologram head yaw calculation. |
| `hologram.bobbingSpeed` | `0.1` | Sine-wave phase increment per server tick for vertical bobbing. |
| `hologram.bobbingAmplitude` | `0.05` | Maximum vertical bobbing distance in blocks. |

---

# rotationSpeed

Current calculation:

```text
Yaw = serverTick × rotationSpeed
```

modulo:

```text
360 degrees
```

With the default:

```text
3 degrees per tick
```

the head rotates approximately:

```text
60 degrees per second
```

at 20 TPS.

Negative values are accepted because this setting only requires a finite number.

A negative value reverses the rotation direction.

---

# bobbingSpeed

Default:

```text
0.1
```

Current bob calculation:

```text
sin(serverTick × bobbingSpeed)
× bobbingAmplitude
```

This value is a sine-wave phase speed rather than blocks per second.

Negative finite values are accepted and simply reverse the phase direction.

---

# bobbingAmplitude

Default:

```text
0.05 blocks
```

Minimum:

```text
0
```

Setting:

```json
"bobbingAmplitude": 0.0
```

disables vertical movement while leaving the rotating head and text hologram active.

---

# Hologram Countdown

The Death Chest hologram countdown is based on the same wall-clock expiry time created for the Death Chest.

Text is updated approximately once per second.

The hologram itself does not have a separate configurable lifetime.

---

# Hologram Cleanup

Hologram maintenance does not force-load distant chunks.

When the associated Death Chest is removed or resolved, Eroded World removes hologram entities near that known Death Chest position.

Orphan cleanup is also performed for loaded chunks by the dedicated cleanup system.

There is no config option for the cleanup radius or update frequency in `death.json`.

---

# Validation

The native configuration system validates:

```text
chest.protectionTicks >= 0

protection.minMinutes >= 0
protection.maxMinutes >= protection.minMinutes
protection.minutesPerBlock >= 0

respawnProtection.durationTicks >= 0
respawnProtection.clearTargetRadius = 0.0–128.0

compass.heartbeat.minInterval >= 1
compass.heartbeat.maxInterval >= minInterval
compass.heartbeat.dropCleanupRadius = 0.0–128.0

compass.stress.minDistance >= 0
compass.stress.maxDistance >= minDistance

compass.darknessBreak.durationTicks >= 0
compass.darknessBreak.cooldownTicks >= 0
compass.darknessBreak.maxDarkness = 0.0–1.0

compassWeapon.damage >= 0
compassWeapon.cooldownTicks >= 0

hologram.rotationSpeed = finite number
hologram.bobbingSpeed = finite number
hologram.bobbingAmplitude >= 0
```

Invalid values are rejected during startup or:

```mcfunction
/eroded reload
```

See:

[[Configuration Guide]]

---

# Recommended Tuning

## Give players more recovery time

With the default distance-based system, increase:

```json
"protection": {
  "minMinutes": 5,
  "maxMinutes": 30,
  "minutesPerBlock": 0.015
}
```

Do **not** rely on `chest.protectionTicks` while `distanceBased` remains enabled.

---

## Use a fixed recovery time

Set:

```json
"protection": {
  "distanceBased": false
},
"chest": {
  "protectionTicks": 12000
}
```

This gives:

```text
12000 ticks = 10 minutes
```

for every Death Chest.

---

## Disable Respawn Protection

Set:

```json
"respawnProtection": {
  "enabled": false
}
```

This is preferable to setting `durationTicks` to zero because runtime duration is clamped to at least one tick.

---

## Keep Respawn Protection but allow damage

Set:

```json
"respawnProtection": {
  "preventDamage": false
}
```

Target clearing and other enabled protection behavior can remain active.

---

## Allow attacking without losing Respawn Protection

Set:

```json
"respawnProtection": {
  "cancelOnAttack": false
}
```

---

## Make Compass heartbeat react farther away

Increase:

```json
"compass": {
  "stress": {
    "maxDistance": 256.0
  }
}
```

Stress will then fade across a larger distance.

---

## Make Compass heartbeat faster

Lower both intervals:

```json
"heartbeat": {
  "minInterval": 20,
  "maxInterval": 80
}
```

This gives approximately:

```text
1–4 seconds
```

between pulses while stress is active.

---

## Make Darkness Break stronger

Lower:

```json
"maxDarkness": 0.10
```

---

## Make Darkness Break last longer

Increase:

```json
"durationTicks": 240
```

which equals:

```text
12 seconds
```

---

## Make Darkness Break independent of Death Chest

Set:

```json
"requireValidTarget": false
```

The Return Compass can then trigger Darkness Break without an active Death Memory.

---

## Disable Return Compass PvP damage

Set:

```json
"compassWeapon": {
  "damagePlayers": false
}
```

Hostile-mob damage can remain enabled.

---

## Disable Compass weapon entirely

Set:

```json
"compassWeapon": {
  "enabled": false
}
```

Tracking and Darkness Break remain separate compass functions.

---

# Default Configuration Summary

```json
{
  "chest": {
    "protectionTicks": 6000
  },
  "protection": {
    "distanceBased": true,
    "minMinutes": 3,
    "maxMinutes": 20,
    "minutesPerBlock": 0.01,
    "useSpawnIfNoBed": true
  },
  "respawnProtection": {
    "enabled": true,
    "durationTicks": 600,
    "clearTargetRadius": 12.0,
    "preventDamage": true,
    "clearMobTargets": true,
    "cancelOnAttack": true,
    "showMessage": true
  },
  "compass": {
    "heartbeat": {
      "minInterval": 40,
      "maxInterval": 120,
      "dropCleanupRadius": 2.5
    },
    "stress": {
      "minDistance": 8.0,
      "maxDistance": 128.0
    },
    "darknessBreak": {
      "enabled": true,
      "durationTicks": 160,
      "cooldownTicks": 600,
      "maxDarkness": 0.25,
      "requireValidTarget": true
    }
  },
  "compassWeapon": {
    "enabled": true,
    "damage": 8.0,
    "cooldownTicks": 13,
    "damageHostileMobs": true,
    "damagePlayers": true,
    "damageOtherLivingEntities": false,
    "requireActiveDeathMemory": true
  },
  "hologram": {
    "rotationSpeed": 3.0,
    "bobbingSpeed": 0.1,
    "bobbingAmplitude": 0.05
  }
}
```

---

# Current Implementation Notes

Important current-build behaviors:

- `chest.protectionTicks` is ignored while distance-based protection is enabled.
- Death Chest expiry is wall-clock based and survives server restarts.
- Expired Death Chests in unloaded chunks wait for the chunk to load before cleanup.
- Respawn Protection `durationTicks = 0` still becomes at least one tick.
- `clearTargetRadius < 1` is currently treated as `1`.
- `compass.heartbeat.dropCleanupRadius` is a dropped-compass cleanup radius, not a heartbeat range.
- Darkness Break duration is clamped to at least one tick.
- Compass weapon cooldown is clamped to at least one tick after a successful hit.
- post-death Energy `55%` and Slowness I `60 seconds` are hard-coded and are not present in `death.json`.
- multiple Death Chest target priority is based on total stored item count, not item rarity.

---

# Related Pages

- [[Death System]]
- [[Special Items & Blocks]]
- [[Darkness & Atmosphere]]
- [[Energy & Stamina]]
- [[Configuration Guide]]
