File:

```text
config/ErodedWorld/darkness.json
```

---

## Global


| Setting | Default | Meaning |
|---|---:|---|
| `enabled` | `true` | Enables or disables the entire Darkness & Atmosphere system. |

---

## Server: mob light behavior

| Setting | Default | Meaning |
|---|---:|---|
| `server.mobLightFearEnabled` | `true` | Enables mob fear behavior around light sources. |
| `server.fearLightThreshold` | `4` | Light level at or above which sensitive mobs start reacting with fear. |
| `server.suppressLightThreshold` | `7` | Light level high enough to suppress or weaken certain darkness-related mob behavior. |
| `server.lightSearchRadius` | `8` | Radius in blocks used by mobs when searching for nearby light sources. |
| `server.postLightCooldownTicks` | `12` | Cooldown after a mob reacts to light before it can react again. |
| `server.flickerStages` | `3` | Number of flicker stages used when a light source is being affected. |
| `server.escapeSpeed` | `1.2` | Movement speed multiplier used when a mob escapes from light. |
| `server.escapeDistance` | `5` | Distance mobs try to move away from dangerous or unwanted light sources. |

---

## Server: Light Eater

| Setting | Default | Meaning |
|---|---:|---|
| `server.lightEaterEnabled` | `true` | Enables mutated mobs or darkness entities to damage, flicker, or extinguish nearby light sources. |
| `server.lightEaterCheckInterval` | `40` | How often the Light Eater system checks for nearby lights, in ticks. `20` ticks = 1 second. |
| `server.lightEaterRadius` | `2` | Radius in blocks around the mob where light sources can be affected. |
| `server.maxLightActionsPerTick` | `6` | Maximum number of light-related actions the system can perform per tick. Helps limit server load. |
| `server.threatRequired` | `0.6` | Minimum local threat value required before Light Eater behavior can activate. |

---

## Server: Warding Lamp

| Setting | Default | Meaning |
|---|---:|---|
| `server.wardingLamp.durationSeconds` | `120` | How long the Warding Lamp effect lasts, in seconds. |
| `server.wardingLamp.skyLightMax` | `7` | Maximum sky light level where the lamp is allowed to work. Higher sky light means the area is considered too safe or too exposed. |
| `server.wardingLamp.undergroundY` | `60` | Y-level used to determine whether the player is underground. |
| `server.wardingLamp.lightLevel` | `15` | Light level created by the Warding Lamp. `15` is the strongest vanilla light level. |

---

## Client: visuals and audio

| Setting | Default | Meaning |
|---|---:|---|
| `client.visualDarknessEnabled` | `true` | Enables or disables the client-side darkness overlay and visual darkness effects. |
| `client.fadeSpeed` | `0.015` | Controls how quickly the main darkness effect fades in or out. Higher values react faster. |
| `client.eyeSmoothing` | `0.03` | Controls how smoothly the player's eyes adapt to darkness or light. |
| `client.enterThreshold` | `0.6` | Darkness threshold required before the client considers the player to be entering dangerous darkness. |
| `client.graceTicks` | `80` | Delay before full darkness pressure applies after entering darkness. `20` ticks = 1 second. |
| `client.samples` | `6` | Number of light samples used to evaluate darkness around the player. More samples can be smoother but slightly heavier. |
| `client.sampleStart` | `1.5` | Starting distance for darkness sampling around the player. |
| `client.sampleStep` | `1.8` | Distance between individual darkness samples. |
| `client.blockCurve` | `1.3` | Curve strength for block light influence. Higher values make block light behavior feel sharper. |
| `client.skyCurve` | `1.4` | Curve strength for sky light influence. Higher values make sky light transitions more dramatic. |
| `client.localSmoothing` | `0.02` | Smooths local darkness changes to avoid sudden visual jumps. |
| `client.heartbeatEnabled` | `true` | Enables or disables the heartbeat sound effect in dangerous darkness. |
| `client.skySafeThreshold` | `10` | Sky light level at or above which the area is considered safe from strong darkness effects. |
| `client.heartbeatVolume` | `0.8` | Base volume of the darkness heartbeat sound. |
| `client.heartbeatPitch` | `1.0` | Base pitch of the darkness heartbeat sound. |
| `client.darknessMaxAlpha` | `220` | Maximum opacity of the darkness overlay. Higher values make darkness more visually intense. |
| `client.darknessFadeSpeed` | `0.08` | Controls how quickly the darkness overlay changes opacity. |
| `client.darknessVignetteEnabled` | `false` | Enables or disables the optional vignette effect around the screen edges. |
| `client.darknessVignetteMaxAlpha` | `90` | Maximum opacity of the darkness vignette. |
| `client.darknessVignetteSize` | `0.18` | Size or spread of the darkness vignette effect. |
| `client.audio.volumeMultiplier` | `1.0` | Player-side multiplier for darkness audio volume. Can be adjusted by sound commands. |
| `client.audio.delayMultiplier` | `1.0` | Player-side multiplier for heartbeat delay. Can be adjusted by sound commands. |

---
> [!NOTE]
> Client settings affect only visuals and audio on the player's machine.  
> Server settings control actual gameplay behavior such as mob reactions, Light Eater behavior, and Warding Lamp rules.

---
> [!TIP]
> If the darkness feels too aggressive, lower `client.darknessMaxAlpha`, increase `client.graceTicks`, or reduce heartbeat intensity with `client.audio.volumeMultiplier`.