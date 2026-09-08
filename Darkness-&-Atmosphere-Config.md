# darkness.json

Configuration file:

```text
config/ErodedWorld/darkness.json
```

This file controls Eroded World's Darkness & Atmosphere systems, including:

- server-side dangerous-darkness state
- hostile mob reactions to light
- Light Eater behavior
- held Warding Lamp
- held and placed Eroded Torch
- client visual darkness
- local light sampling
- heartbeat audio
- calm-down feedback

For gameplay behavior, see:

[[Darkness & Atmosphere]]

---

# Global

Default:

```json
"enabled": true
```

| Setting | Default | Meaning |
|---|---:|---|
| `enabled` | `true` | Master switch for the Darkness & Atmosphere system. |

When disabled, the current implementation disables or suppresses:

- server dangerous-darkness state
- client visual darkness
- heartbeat
- mob light-fear behavior
- Light Eater processing
- held Warding Lamp dynamic light
- held Eroded Torch dynamic light

Placed normal blocks remain normal world blocks.

---

# Server-Side Dangerous Darkness

The player danger-darkness threshold is currently **not configurable** in `darkness.json`.

The server checks approximately once every:

```text
20 ticks = 1 second
```

and considers the player to be in dangerous darkness when:

```text
max(Block Light, Sky Light) < 3
```

This means:

```text
Light level 0–2
```

is dangerous.

The server sends the darkness state to the client only when it changes.

> [!NOTE]
> `fearLightThreshold`, `suppressLightThreshold` and `skySafeThreshold` do not change this server-side player darkness threshold.
>
> They belong to different parts of the system.

---

# Server: Mob Light Behavior

Default:

```json
"mobLightFearEnabled": true,
"fearLightThreshold": 4,
"suppressLightThreshold": 7,
"lightSearchRadius": 8,
"postLightCooldownTicks": 12,
"flickerStages": 3,
"escapeSpeed": 1.2,
"escapeDistance": 5
```

| Setting | Default | Meaning |
|---|---:|---|
| `server.mobLightFearEnabled` | `true` | Enables Eroded mob reactions and aggression suppression around light. |
| `server.fearLightThreshold` | `4` | Block-light level at or above which supported hostile mobs can react to light. |
| `server.suppressLightThreshold` | `7` | Block-light level at or above which hostile targeting can be suppressed in supported dark environments. |
| `server.lightSearchRadius` | `8` | Search radius used when locating nearby block-light sources. |
| `server.postLightCooldownTicks` | `12` | Post-extinguish aggression-pause counter applied to nearby hostile mobs after a Light Eater destroys a light source. |
| `server.flickerStages` | `3` | Number of successful Light Eater stages required before a tracked light source is destroyed. |
| `server.escapeSpeed` | `1.2` | Navigation speed used by the escape-from-light AI goal. |
| `server.escapeDistance` | `5` | Distance used by one of the light-startle escape behaviors. |

---

## mobLightFearEnabled

Default:

```json
"mobLightFearEnabled": true
```

This controls several related behaviors.

Supported hostile mobs can:

- become startled by light
- clear their current target
- move away from block light
- search for darker nearby positions
- refuse some attack targets while standing in sufficiently strong light

The behavior is based on actual local lighting.

It does **not** require Territory Threat.

---

## Skeleton Note

The custom light-fear movement goals are not added to:

```text
AbstractSkeleton
```

entities.

However, the general hostile-targeting suppression check applies to hostile `Monster` entities and is handled separately.

This means skeleton-type mobs do not receive the same custom escape AI as most other hostile monsters.

---

# fearLightThreshold

Default:

```json
"fearLightThreshold": 4
```

Range:

```text
0–15
```

This value is compared against:

```text
Block Light
```

not Sky Light.

At the default setting, supported light-fear behavior can begin at:

```text
Block Light >= 4
```

The same threshold is also used when searching for darker escape positions.

### Lower value

Example:

```json
"fearLightThreshold": 2
```

Mobs react to weaker artificial light.

### Higher value

Example:

```json
"fearLightThreshold": 7
```

Only stronger light triggers the fear behavior.

---

# suppressLightThreshold

Default:

```json
"suppressLightThreshold": 7
```

Range:

```text
0–15
```

When a hostile mob is in a supported dark environment and its current block has:

```text
Block Light >= suppressLightThreshold
```

some attack targeting can be rejected.

The current suppression does **not** apply when:

- the mob is closer than 4 blocks to the target
- the target was the mob's most recent attacker

This prevents the light system from acting as complete combat immunity.

---

# lightSearchRadius

Default:

```json
"lightSearchRadius": 8
```

Range:

```text
0–32
```

The current light search scans positions around the mob in:

- X
- Y
- Z

within the configured radius.

The search selects the nearest position whose Block Light reaches `fearLightThreshold`.

> [!TIP]
> Large values increase the amount of world-light scanning performed by light-reactive mobs.
>
> Keep this value reasonably small on busy servers.

---

# escapeSpeed

Default:

```json
"escapeSpeed": 1.2
```

Requirement:

```text
> 0
```

This is the navigation speed passed to the escape-from-light AI goal.

Higher values make mobs move away from light more aggressively.

---

# escapeDistance

Default:

```json
"escapeDistance": 5
```

Range:

```text
0–64
```

This controls the horizontal target distance used by one of the light-startle behaviors.

It does not guarantee that the mob will move exactly that many blocks.

Pathfinding and terrain still determine the final movement.

---

# postLightCooldownTicks

Default:

```json
"postLightCooldownTicks": 12
```

Minimum:

```text
0
```

This value is applied to nearby hostile mobs when a Light Eater **fully destroys** a light source.

While the post-light memory is active, hostile targeting can be suppressed.

> [!IMPORTANT]
> Despite the `Ticks` name, the current implementation does not decrement this value once per server tick.
>
> It is decremented when the mob's attack-target check consumes the post-light pause.
>
> It should therefore be treated as an aggression-check counter rather than an exact real-time duration in this build.

---

# Light Eater

Default:

```json
"lightEaterEnabled": true,
"lightEaterCheckInterval": 40,
"lightEaterRadius": 2,
"maxLightActionsPerTick": 6,
"threatRequired": 0.6
```

| Setting | Default | Meaning |
|---|---:|---|
| `server.lightEaterEnabled` | `true` | Enables the mutated-mob Light Eater system. |
| `server.lightEaterCheckInterval` | `40` | Interval between Light Eater processing passes. |
| `server.lightEaterRadius` | `2` | Horizontal radius searched around each Light Eater. |
| `server.maxLightActionsPerTick` | `6` | Maximum number of Light Eater actions processed during one Light Eater pass. |
| `server.threatRequired` | `0.6` | Minimum local Territory Threat required for Light Eater behavior. |

---

# lightEaterEnabled

Default:

```json
"lightEaterEnabled": true
```

Light Eater behavior requires:

1. global Darkness enabled
2. Light Eater enabled
3. hostile `Monster`
4. Eroded mutated tag
5. sufficient Territory Threat
6. supported nearby light source

See:

[[Territory System]]

---

# lightEaterCheckInterval

Default:

```json
"lightEaterCheckInterval": 40
```

Minimum:

```text
1 tick
```

Default interval:

```text
40 ticks = 2 seconds
```

Lower values make the Light Eater system react more frequently.

Higher values reduce processing frequency.

---

# Light Eater Player Zones

The current Light Eater processor checks mutated mobs within approximately:

```text
48 blocks
```

of online players.

This 48-block player-zone radius is currently hard-coded.

It is not controlled by:

```text
lightEaterRadius
```

`lightEaterRadius` controls the local light-source search around the mob itself.

---

# lightEaterRadius

Default:

```json
"lightEaterRadius": 2
```

Range:

```text
0–16
```

The current search area is:

```text
X: -radius to +radius
Z: -radius to +radius
Y: -1 to +1
```

With the default value, the mob searches approximately:

```text
5 × 3 × 5
```

positions around itself.

---

# maxLightActionsPerTick

Default:

```json
"maxLightActionsPerTick": 6
```

Range:

```text
0–128
```

This limits how many Light Eater actions can be processed during one Light Eater processing pass.

Because the system only runs every `lightEaterCheckInterval`, a clearer practical interpretation is:

```text
maximum actions per Light Eater check
```

Setting:

```json
"maxLightActionsPerTick": 0
```

effectively prevents Light Eaters from performing light actions while leaving the system enabled.

---

# threatRequired

Default:

```json
"threatRequired": 0.6
```

Range:

```text
0.0–1.0
```

The local Environmental Territory Threat must satisfy:

```text
Threat >= threatRequired
```

before a mutated mob can consume light.

This setting does **not** control:

- normal player darkness
- normal mob light fear
- heartbeat

It only gates Light Eater behavior.

---

# Supported Light Eater Targets

The current implementation recognizes:

- `minecraft:torch`
- `minecraft:wall_torch`
- `minecraft:soul_torch`
- `minecraft:soul_wall_torch`
- `minecraft:lantern`
- `minecraft:soul_lantern`
- `minecraft:campfire`
- `minecraft:soul_campfire`

---

## Current Eroded Torch Limitation

In the audited build, the Light Eater target check does **not** include:

```text
eroded:eroded_torch
eroded:eroded_wall_torch
```

So changing Light Eater config values does not make the current Light Eater implementation target the Eroded Torch.

This is an implementation limitation of this build rather than a config option.

---

# flickerStages

Default:

```json
"flickerStages": 3
```

Minimum:

```text
1
```

Each successful Light Eater action advances the tracked light by one stage.

With the default:

```text
Stage 1 → warning
Stage 2 → warning
Stage 3 → destruction
```

So `3` means the third successful action destroys the source.

If set to:

```json
"flickerStages": 1
```

the first successful Light Eater action destroys the light immediately.

For normal torches, warning stages leave the torch block in place.

For lit campfires, an early warning stage can extinguish the fire before final block destruction.

---

# Warding Lamp

Default:

```json
"wardingLamp": {
  "durationSeconds": 120,
  "skyLightMax": 7,
  "undergroundY": 60,
  "lightLevel": 15
}
```

| Setting | Default | Meaning |
|---|---:|---|
| `server.wardingLamp.durationSeconds` | `120` | Maximum active held-lamp duration in seconds. |
| `server.wardingLamp.skyLightMax` | `7` | Maximum Sky Light for held dynamic-light activation. |
| `server.wardingLamp.undergroundY` | `60` | Y threshold used by the held dynamic-light underground test. |
| `server.wardingLamp.lightLevel` | `15` | Dynamic light level produced by the held lamp. |

---

# durationSeconds

Default:

```json
"durationSeconds": 120
```

The held lamp consumes approximately:

```text
1 durability point per second
```

while its server-side dynamic light is active.

The item's maximum durability is adjusted to approximately:

```text
durationSeconds
```

so the default gives approximately:

```text
120 seconds
```

of active held-light operation.

### Runtime minimum

The implementation enforces a minimum effective durability of:

```text
2
```

Therefore:

```json
"durationSeconds": 0
```

or:

```json
"durationSeconds": 1
```

still results in an effective held-lamp life of approximately:

```text
2 seconds
```

These values do **not** disable the lamp.

Use:

```json
"enabled": false
```

to disable the whole Darkness system.

---

# skyLightMax

Default:

```json
"skyLightMax": 7
```

Range:

```text
0–15
```

The held Warding Lamp's server-side dynamic light can activate when:

```text
Sky Light <= skyLightMax
```

and the player also passes the underground/cover test.

---

# undergroundY

Default:

```json
"undergroundY": 60
```

The held dynamic-light system considers the player underground when either:

```text
Y < undergroundY
```

or:

```text
the player cannot see the sky
```

This value currently has no dedicated range validation beyond normal JSON integer parsing.

---

## Warding Lamp Targeting Difference

The hostile-targeting protection of the Warding Lamp currently uses a separate hard-coded underground rule:

```text
Y < 50
OR cannot see sky
```

while still using:

```text
Sky Light <= 7
```

for that targeting behavior.

Therefore:

```text
server.wardingLamp.undergroundY
```

currently controls the **dynamic-light handler**, but not every Warding Lamp behavior.

---

# lightLevel

Default:

```json
"lightLevel": 15
```

Validated range:

```text
0–15
```

The held dynamic-light handler currently clamps the effective light to:

```text
1–15
```

Therefore:

```json
"lightLevel": 0
```

does not disable the held light.

It currently produces effective dynamic light level:

```text
1
```

---

# Placed Warding Lamp

The following behavior is **not configurable** in `darkness.json`:

- placed Warding Lamp monster-clear radius
- placed Warding Lamp self-destruction

The current placed lamp uses a fixed radius of:

```text
8 blocks
```

and destroys itself immediately after activation.

---

# Eroded Torch

Default:

```json
"erodedTorch": {
  "enabled": true,
  "maxChargeTicks": 2400,
  "rechargeIntervalTicks": 20,
  "rechargeAmount": 1,
  "drainOnlyInDarkness": true,
  "placedLightLevel": 15,
  "activeSkyLightMax": 7,
  "activeNightStartTime": 12000,
  "activeNightEndTime": 23000,
  "rechargeHeldWhenInactive": true
}
```

---

## Eroded Torch Settings

| Setting | Default | Meaning |
|---|---:|---|
| `server.erodedTorch.enabled` | `true` | Enables the held Eroded Torch dynamic-light / charge system. |
| `server.erodedTorch.maxChargeTicks` | `2400` | Configured charge duration expressed in Minecraft ticks, converted internally to one-second durability units. |
| `server.erodedTorch.rechargeIntervalTicks` | `20` | Interval between recharge operations. |
| `server.erodedTorch.rechargeAmount` | `1` | Number of internal charge units restored per recharge interval. One current charge unit is approximately one second of held-light use. |
| `server.erodedTorch.drainOnlyInDarkness` | `true` | Only activates/drains the held torch in configured night, shade or covered conditions. |
| `server.erodedTorch.placedLightLevel` | `15` | Light level for placed Eroded Torch blocks and the held dynamic light. |
| `server.erodedTorch.activeSkyLightMax` | `7` | Sky-light threshold used by the held torch's shade/cover activation test. |
| `server.erodedTorch.activeNightStartTime` | `12000` | Start of the configured active night-time interval. |
| `server.erodedTorch.activeNightEndTime` | `23000` | End of the configured active night-time interval. |
| `server.erodedTorch.rechargeHeldWhenInactive` | `true` | Allows a currently held torch to recharge when its environment is inactive. |

---

# erodedTorch.enabled

Default:

```json
"enabled": true
```

When disabled:

- held Eroded Torch dynamic light is removed
- Eroded Torch charge/recharge processing stops

The placed Eroded Torch block still exists as a registered block.

---

# maxChargeTicks

Default:

```json
"maxChargeTicks": 2400
```

Minimum:

```text
1
```

The current item system converts this value with approximately:

```text
ceil(maxChargeTicks / 20)
```

to the item's durability-based charge units.

With the default:

```text
2400 / 20 = 120
```

the held torch therefore provides approximately:

```text
120 seconds
```

of active use.

> [!NOTE]
> The config name is still in ticks, but the actual item durability is stored in one-second-style units in this build.

---

# rechargeIntervalTicks

Default:

```json
"rechargeIntervalTicks": 20
```

Minimum:

```text
1
```

Default:

```text
20 ticks = 1 second
```

At every recharge interval:

- non-held Eroded Torches in the player inventory can recharge
- an inactive held torch can also recharge if `rechargeHeldWhenInactive` is enabled

---

# rechargeAmount

Default:

```json
"rechargeAmount": 1
```

Minimum:

```text
0
```

The current implementation subtracts this amount directly from item damage.

Because one internal damage/charge step represents approximately one active second:

```text
rechargeAmount = 1
```

restores approximately:

```text
1 second of held-light charge
```

per recharge interval.

Setting:

```json
"rechargeAmount": 0
```

effectively disables automatic recharge.

---

# drainOnlyInDarkness

Default:

```json
"drainOnlyInDarkness": true
```

When `true`, the held torch activates when either:

1. current day time is inside the configured night interval
2. the player cannot see the sky
3. Sky Light is at or below `activeSkyLightMax`

The actual condition is effectively:

```text
Night interval
OR covered / low skylight
```

When none of these conditions apply:

- the held dynamic light is removed
- the held torch does not drain
- it can recharge if `rechargeHeldWhenInactive` is enabled

---

## Disable Environmental Activation

If:

```json
"drainOnlyInDarkness": false
```

the held Eroded Torch is treated as active whenever it has charge and is being held.

Its charge then drains regardless of night or skylight conditions.

---

# activeNightStartTime / activeNightEndTime

Defaults:

```json
"activeNightStartTime": 12000,
"activeNightEndTime": 23000
```

Allowed values:

```text
0–23999
```

The interval supports both:

- normal ranges where `start <= end`
- wrap-around ranges where `start > end`

Example wrap-around:

```json
"activeNightStartTime": 18000,
"activeNightEndTime": 2000
```

means:

```text
18000–23999
OR
0–2000
```

---

# activeSkyLightMax

Default:

```json
"activeSkyLightMax": 7
```

Range:

```text
0–15
```

The held torch treats the environment as sufficiently shadowed when:

```text
Sky Light <= activeSkyLightMax
```

This works together with the direct-sky check.

---

# placedLightLevel

Default:

```json
"placedLightLevel": 15
```

Range:

```text
0–15
```

This value controls two things:

1. light emitted by placed Eroded Torch blocks
2. held Eroded Torch dynamic light

For placed blocks, effective range is:

```text
0–15
```

For the held dynamic light, the current runtime clamp is:

```text
1–15
```

Therefore:

```json
"placedLightLevel": 0
```

creates a placed Eroded Torch with no emitted block light, but the held dynamic-light path currently still uses effective light level `1`.

---

# rechargeHeldWhenInactive

Default:

```json
"rechargeHeldWhenInactive": true
```

When enabled, a held Eroded Torch can recharge while it is currently inactive because the environment does not require its light.

The held torch does not use the normal inventory recharge pass while being held.

This setting provides the separate held-item recharge path.

---

# Client: Visual Darkness

Default:

```json
"visualDarknessEnabled": true,
"fadeSpeed": 0.015,
"eyeSmoothing": 0.03,
"enterThreshold": 0.6,
"graceTicks": 80,
"darknessMaxAlpha": 220,
"darknessFadeSpeed": 0.08,
"darknessVignetteEnabled": false,
"darknessVignetteMaxAlpha": 90,
"darknessVignetteSize": 0.18
```

---

## Client Visual Settings

| Setting | Default | Meaning |
|---|---:|---|
| `client.visualDarknessEnabled` | `true` | Enables the client visual Darkness system and its latched darkness-active state. |
| `client.fadeSpeed` | `0.015` | Maximum per-client-tick movement of the main eye-darkness alpha toward its smoothed target. |
| `client.eyeSmoothing` | `0.03` | Smoothing factor used when moving the eye-adaptation target toward dark or light. |
| `client.enterThreshold` | `0.6` | Minimum smoothed darkness intensity required before the darkness-active state can latch. |
| `client.graceTicks` | `80` | Number of client ticks the darkness-active state can remain latched after the main entry condition ends. |
| `client.darknessMaxAlpha` | `220` | Maximum alpha of the full-screen black overlay. |
| `client.darknessFadeSpeed` | `0.08` | Current fast-clear smoothing used when strong local block light is detected. |
| `client.darknessVignetteEnabled` | `false` | Enables the optional screen-edge vignette. |
| `client.darknessVignetteMaxAlpha` | `90` | Maximum vignette alpha. |
| `client.darknessVignetteSize` | `0.18` | Requested vignette edge size as a fraction of the smaller screen dimension. |

---

# visualDarknessEnabled

Default:

```json
"visualDarknessEnabled": true
```

When disabled:

- the visual Darkness state is not considered active
- the Darkness visual overlay is suppressed
- calm-down feedback does not trigger through the normal Darkness flow

Server-side Darkness and mob systems are still controlled separately by the top-level:

```json
"enabled": true
```

---

# fadeSpeed

Default:

```json
"fadeSpeed": 0.015
```

Requirement:

```text
>= 0
```

Runtime clamp:

```text
0.001–1.0
```

This setting moves the main eye-darkness alpha toward the smoothed eye target.

Higher values react faster.

Lower values make darkness enter/leave more slowly.

A configured value of `0` is accepted by validation but currently becomes:

```text
0.001
```

at runtime.

---

# eyeSmoothing

Default:

```json
"eyeSmoothing": 0.03
```

Requirement:

```text
>= 0
```

Runtime clamp:

```text
0.001–1.0
```

This controls how quickly the intermediate eye target responds to the server's binary dark/light state.

Higher values reduce adaptation delay.

---

# enterThreshold

Default:

```json
"enterThreshold": 0.6
```

Range:

```text
0.0–1.0
```

The client compares this against the greater of:

- eye-darkness alpha
- smoothed local darkness

The condition must also remain valid for a hard-coded:

```text
20 client ticks
```

before the darkness-active state fully latches.

That 20-tick entry-stability duration is currently not configurable.

---

# graceTicks

Default:

```json
"graceTicks": 80
```

Minimum:

```text
0
```

Default:

```text
80 ticks ≈ 4 seconds
```

After Darkness has fully latched, this value allows the client darkness-active state to remain active briefly after the main entry condition disappears.

It helps prevent rapid heartbeat/state flickering near light boundaries.

---

# darknessMaxAlpha

Default:

```json
"darknessMaxAlpha": 220
```

Range:

```text
0–255
```

This is the maximum opacity of the black full-screen overlay.

Examples:

```text
0   = no black overlay
128 = approximately half opacity
220 = very dark
255 = fully opaque black at maximum darkness
```

The actual current opacity is:

```text
darknessMaxAlpha × smoothed darkness intensity
```

---

# darknessFadeSpeed

Default:

```json
"darknessFadeSpeed": 0.08
```

Requirement:

```text
>= 0
```

Despite the name, this is **not** the general full-screen overlay interpolation speed.

The current implementation uses this value specifically when local sampled block light reaches approximately:

```text
12 or higher
```

to clear the smoothed local-darkness component faster.

The final HUD overlay itself also has an internal hard-coded smoothing factor.

---

# Darkness Vignette

Default:

```json
"darknessVignetteEnabled": false,
"darknessVignetteMaxAlpha": 90,
"darknessVignetteSize": 0.18
```

When enabled, an additional dark gradient is rendered around the screen edges.

---

# darknessVignetteMaxAlpha

Range:

```text
0–255
```

This controls the maximum opacity of the edge vignette.

---

# darknessVignetteSize

Validated range:

```text
0.0–1.0
```

However, the current renderer clamps the effective value to:

```text
0.05–0.30
```

Therefore:

```json
"darknessVignetteSize": 0.01
```

currently behaves as approximately:

```text
0.05
```

and:

```json
"darknessVignetteSize": 0.80
```

currently behaves as approximately:

```text
0.30
```

---

# Client: Light Sampling

Default:

```json
"samples": 6,
"sampleStart": 1.5,
"sampleStep": 1.8,
"blockCurve": 1.3,
"skyCurve": 1.4,
"localSmoothing": 0.02
```

| Setting | Default | Meaning |
|---|---:|---|
| `client.samples` | `6` | Number of view-direction block-light samples. |
| `client.sampleStart` | `1.5` | Distance to the first sample. |
| `client.sampleStep` | `1.8` | Distance between later samples. |
| `client.blockCurve` | `1.3` | Exponent controlling block-light response. |
| `client.skyCurve` | `1.4` | Exponent controlling sky-light limiting. |
| `client.localSmoothing` | `0.02` | Smoothing factor for local sampled darkness. |

---

# samples

Default:

```json
"samples": 6
```

Range:

```text
1–64
```

The client samples positions in the direction the player is looking.

Samples that are inside a full collision block are skipped.

The remaining sample Block Light values are averaged and compared with the Block Light at the player's eye area.

The brighter of those two values is used.

---

# sampleStart

Default:

```json
"sampleStart": 1.5
```

Minimum:

```text
0
```

Distance in blocks to the first view-direction sample.

---

# sampleStep

Default:

```json
"sampleStep": 1.8
```

Requirement:

```text
> 0
```

Each later sample is approximately:

```text
sampleStart + index × sampleStep
```

blocks along the player's view direction.

With defaults, the six distances are approximately:

```text
1.5
3.3
5.1
6.9
8.7
10.5
```

---

# blockCurve

Default:

```json
"blockCurve": 1.3
```

Requirement:

```text
> 0
```

This exponent is used in more than one block-light part of the client Darkness calculation.

Higher values make the darkness response curve more nonlinear.

---

# skyCurve

Default:

```json
"skyCurve": 1.4
```

Requirement:

```text
> 0
```

This exponent shapes how Sky Light reduces visual darkness.

---

# localSmoothing

Default:

```json
"localSmoothing": 0.02
```

Requirement:

```text
>= 0
```

Runtime minimum:

```text
0.001
```

Higher values make local sampled darkness react faster to light changes.

---

# Client: Heartbeat

Default:

```json
"heartbeatEnabled": true,
"skySafeThreshold": 10,
"heartbeatVolume": 0.8,
"heartbeatPitch": 1.0
```

| Setting | Default | Meaning |
|---|---:|---|
| `client.heartbeatEnabled` | `true` | Enables Warden-style heartbeat while the Darkness state is active. |
| `client.skySafeThreshold` | `10` | Eye-level Sky Light at or above which the heartbeat is skipped. |
| `client.heartbeatVolume` | `0.8` | Base heartbeat volume before the player's audio multiplier is applied. |
| `client.heartbeatPitch` | `1.0` | Heartbeat sound pitch. |

---

# Heartbeat Timing

Heartbeat base interval is currently hard-coded between:

```text
40–120 ticks
```

or approximately:

```text
2–6 seconds
```

The darker the local light state becomes, the shorter the interval becomes.

The result is then multiplied by:

```text
client.audio.delayMultiplier
```

There is currently no separate config entry for the base `40` and `120` heartbeat limits.

---

# skySafeThreshold

Default:

```json
"skySafeThreshold": 10
```

Range:

```text
0–15
```

Before playing a heartbeat, the client checks Sky Light at the player's eye position.

If:

```text
Sky Light >= skySafeThreshold
```

the heartbeat is skipped.

This setting affects heartbeat only.

It does not change the server dangerous-darkness threshold.

---

# heartbeatVolume

Default:

```json
"heartbeatVolume": 0.8
```

Minimum:

```text
0
```

Actual heartbeat volume is approximately:

```text
heartbeatVolume × audio.volumeMultiplier
```

with the audio multiplier clamped at runtime.

---

# heartbeatPitch

Default:

```json
"heartbeatPitch": 1.0
```

Requirement:

```text
> 0
```

Controls the pitch passed to the Warden heartbeat sound.

---

# Client: Calm-Down

Default:

```json
"calmDown": {
  "enabled": true,
  "fadeTicks": 40,
  "volume": 0.6,
  "pitchMin": 0.9,
  "pitchRand": 0.2
}
```

| Setting | Default | Meaning |
|---|---:|---|
| `client.calmDown.enabled` | `true` | Enables calm-down breath feedback after leaving server darkness. |
| `client.calmDown.fadeTicks` | `40` | Duration of the calm-down visual fade helper. |
| `client.calmDown.volume` | `0.6` | Volume of the breath sound. |
| `client.calmDown.pitchMin` | `0.9` | Minimum pitch. |
| `client.calmDown.pitchRand` | `0.2` | Added random pitch range. |

---

# calmDown.fadeTicks

Default:

```text
40 ticks ≈ 2 seconds
```

The calm-down effect also plays:

```text
minecraft:entity.player.breath
```

when triggered.

---

# calmDown Pitch

The final pitch is approximately:

```text
pitchMin + random(0.0, pitchRand)
```

With defaults:

```text
0.9–1.1
```

---

# Client: Audio Tuning

Default:

```json
"audio": {
  "volumeMultiplier": 1.0,
  "delayMultiplier": 1.0
}
```

These values can also be changed by player commands.

See:

[[Commands]]

---

# volumeMultiplier

Default:

```json
"volumeMultiplier": 1.0
```

Validation allows:

```text
>= 0
```

but the current heartbeat runtime clamps the effective multiplier to:

```text
0.1–1.0
```

So values above `1.0` do not increase heartbeat volume beyond the normal maximum in the current implementation.

Values below `0.1` are effectively treated as `0.1` by heartbeat playback.

---

# delayMultiplier

Default:

```json
"delayMultiplier": 1.0
```

Validation allows:

```text
>= 0
```

but heartbeat timing currently clamps it to:

```text
0.5–2.0
```

Lower values produce faster heartbeat timing.

Higher values produce slower heartbeat timing.

---

# Sound Commands

Players can modify these two values through:

```mcfunction
/eroded sound volume <1-10>
```

and:

```mcfunction
/eroded sound delay <1-10>
```

The resulting client values are saved back into `darkness.json`.

See:

[[Commands]]

---

# showTorchChargeHud

Default:

```json
"showTorchChargeHud": true
```

Despite the `Hud` name, the current implementation controls the Eroded Torch's **item durability/charge bar**.

When enabled:

- the charge bar is shown on a damageable Eroded Torch
- the bar appears once the torch has used some charge

When disabled:

- the item charge bar is hidden

It does not create a separate screen overlay or standalone HUD widget.

---

# Validation Summary

The native configuration system validates important Darkness settings before activation.

Examples:

```text
fearLightThreshold: 0–15
suppressLightThreshold: 0–15
lightSearchRadius: 0–32
postLightCooldownTicks: >= 0
flickerStages: >= 1
escapeSpeed: > 0 and finite
escapeDistance: 0–64

lightEaterCheckInterval: >= 1
lightEaterRadius: 0–16
maxLightActionsPerTick: 0–128
threatRequired: 0.0–1.0

wardingLamp.durationSeconds: >= 0
wardingLamp.skyLightMax: 0–15
wardingLamp.lightLevel: 0–15

erodedTorch.maxChargeTicks: >= 1
erodedTorch.rechargeIntervalTicks: >= 1
erodedTorch.rechargeAmount: >= 0
erodedTorch.placedLightLevel: 0–15
erodedTorch.activeSkyLightMax: 0–15
erodedTorch.activeNightStartTime: 0–23999
erodedTorch.activeNightEndTime: 0–23999

client.enterThreshold: 0.0–1.0
client.darknessMaxAlpha: 0–255
client.darknessVignetteMaxAlpha: 0–255
client.darknessVignetteSize: 0.0–1.0
client.samples: 1–64
client.sampleStart: >= 0
client.sampleStep: > 0
client.blockCurve: > 0
client.skyCurve: > 0
client.skySafeThreshold: 0–15
```

Invalid values are rejected by Eroded World's native configuration system.

See:

[[Configuration Guide]]

---

# Recommended Tuning

## Make visual Darkness weaker

Decrease:

```json
"darknessMaxAlpha": 180
```

You can also make adaptation faster with:

```json
"fadeSpeed": 0.025,
"eyeSmoothing": 0.05
```

---

## Make visual Darkness more aggressive

Increase:

```json
"darknessMaxAlpha": 240
```

and lower:

```json
"enterThreshold": 0.5
```

A lower entry threshold allows the active Darkness state to latch sooner.

---

## Reduce heartbeat frequency

Increase:

```json
"audio": {
  "delayMultiplier": 1.5
}
```

---

## Reduce heartbeat volume

Decrease:

```json
"heartbeatVolume": 0.6
```

or:

```json
"audio": {
  "volumeMultiplier": 0.7
}
```

---

## Make mobs react to weaker light

Decrease:

```json
"fearLightThreshold": 3
```

---

## Make light suppress targeting more easily

Decrease:

```json
"suppressLightThreshold": 5
```

---

## Make Light Eaters less aggressive

Increase:

```json
"lightEaterCheckInterval": 80
```

and/or increase:

```json
"threatRequired": 0.75
```

You can also increase:

```json
"flickerStages": 4
```

so lights require more successful Light Eater actions before destruction.

---

## Disable Light Eaters Only

Set:

```json
"lightEaterEnabled": false
```

Normal visual Darkness and mob light-fear behavior remain available.

---

## Disable Mob Light Fear Only

Set:

```json
"mobLightFearEnabled": false
```

This disables the custom normal light-fear/aggression-suppression behavior.

Light Eaters are controlled separately by:

```json
"lightEaterEnabled": true
```

---

## Increase Warding Lamp Life

Set:

```json
"wardingLamp": {
  "durationSeconds": 240
}
```

This gives approximately:

```text
4 minutes
```

of active held-light operation.

---

## Make Eroded Torch Last Longer

Increase:

```json
"erodedTorch": {
  "maxChargeTicks": 4800
}
```

This produces approximately:

```text
240 seconds
```

of active held-light charge.

---

## Recharge Eroded Torch Faster

Keep:

```json
"rechargeIntervalTicks": 20
```

and increase:

```json
"rechargeAmount": 2
```

This restores approximately:

```text
2 seconds of charge per second
```

with the current charge representation.

---

# Default Configuration Summary

```json
{
  "enabled": true,
  "server": {
    "mobLightFearEnabled": true,
    "fearLightThreshold": 4,
    "suppressLightThreshold": 7,
    "lightSearchRadius": 8,
    "postLightCooldownTicks": 12,
    "flickerStages": 3,
    "escapeSpeed": 1.2,
    "escapeDistance": 5,
    "lightEaterEnabled": true,
    "lightEaterCheckInterval": 40,
    "lightEaterRadius": 2,
    "maxLightActionsPerTick": 6,
    "threatRequired": 0.6,
    "wardingLamp": {
      "durationSeconds": 120,
      "skyLightMax": 7,
      "undergroundY": 60,
      "lightLevel": 15
    },
    "erodedTorch": {
      "enabled": true,
      "maxChargeTicks": 2400,
      "rechargeIntervalTicks": 20,
      "rechargeAmount": 1,
      "drainOnlyInDarkness": true,
      "placedLightLevel": 15,
      "activeSkyLightMax": 7,
      "activeNightStartTime": 12000,
      "activeNightEndTime": 23000,
      "rechargeHeldWhenInactive": true
    }
  },
  "client": {
    "visualDarknessEnabled": true,
    "fadeSpeed": 0.015,
    "eyeSmoothing": 0.03,
    "enterThreshold": 0.6,
    "graceTicks": 80,
    "darknessMaxAlpha": 220,
    "darknessFadeSpeed": 0.08,
    "darknessVignetteEnabled": false,
    "darknessVignetteMaxAlpha": 90,
    "darknessVignetteSize": 0.18,
    "samples": 6,
    "sampleStart": 1.5,
    "sampleStep": 1.8,
    "blockCurve": 1.3,
    "skyCurve": 1.4,
    "localSmoothing": 0.02,
    "heartbeatEnabled": true,
    "skySafeThreshold": 10,
    "heartbeatVolume": 0.8,
    "heartbeatPitch": 1.0,
    "calmDown": {
      "enabled": true,
      "fadeTicks": 40,
      "volume": 0.6,
      "pitchMin": 0.9,
      "pitchRand": 0.2
    },
    "audio": {
      "volumeMultiplier": 1.0,
      "delayMultiplier": 1.0
    },
    "showTorchChargeHud": true
  }
}
```

---

# Related Pages

- [[Darkness & Atmosphere]]
- [[Territory System]]
- [[Special Items & Blocks]]
- [[Death System]]
- [[Commands]]
- [[Configuration Guide]]
