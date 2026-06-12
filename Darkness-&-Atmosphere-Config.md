# darkness.json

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

## Server: light eater

| Setting | Default | Meaning |
|---|---:|---|
| `server.lightEaterEnabled` | `true` | Enables or disables the Light Eater system. |
| `server.lightEaterCheckInterval` | `40` | How often the Light Eater system checks for light sources. 20 ticks = 1 second. |
| `server.lightEaterRadius` | `2` | Radius in blocks used when looking for nearby light sources to affect. |
| `server.maxLightActionsPerTick` | `6` | Maximum number of light-related actions that can be processed per tick. |
| `server.threatRequired` | `0.6` | Minimum threat level required before the Light Eater system becomes active. |

---

## Server: warding lamp

| Setting | Default | Meaning |
|---|---:|---|
| `server.wardingLamp.durationSeconds` | `120` | Duration of the Warding Lamp effect in seconds. |
| `server.wardingLamp.skyLightMax` | `7` | Maximum sky light level where the lamp is considered useful in darkness. |
| `server.wardingLamp.undergroundY` | `60` | Y-level threshold used to determine underground lamp behavior. |
| `server.wardingLamp.lightLevel` | `15` | Light level created by the Warding Lamp. |

---

## Server: eroded torch

| Setting | Default | Meaning |
|---|---:|---|
| `server.erodedTorch.enabled` | `true` | Enables or disables the handheld Eroded Torch system. |
| `server.erodedTorch.maxChargeTicks` | `2400` | Maximum torch charge in ticks. 20 ticks = 1 second. |
| `server.erodedTorch.rechargeIntervalTicks` | `20` | How often the torch recharges when it is allowed to recover. |
| `server.erodedTorch.rechargeAmount` | `1` | Amount of charge restored per recharge interval. |
| `server.erodedTorch.drainOnlyInDarkness` | `true` | If enabled, the torch drains charge only in darkness, shade, caves, or active night conditions. |
| `server.erodedTorch.placedLightLevel` | `15` | Light level used by placed or handheld Eroded Torch light. |
| `server.erodedTorch.activeSkyLightMax` | `7` | Maximum sky light level where the held torch becomes active because of darkness or shade. |
| `server.erodedTorch.activeNightStartTime` | `12000` | Minecraft day time when the torch starts treating the world as night. |
| `server.erodedTorch.activeNightEndTime` | `23000` | Minecraft day time when the torch stops treating the world as night. |
| `server.erodedTorch.rechargeHeldWhenInactive` | `true` | Allows the held torch to recharge while it is inactive. |

---

## Client: visual darkness

| Setting | Default | Meaning |
|---|---:|---|
| `client.visualDarknessEnabled` | `true` | Enables or disables the client-side visual darkness overlay. |
| `client.fadeSpeed` | `0.015` | Speed of the general fade transition into or out of darkness. |
| `client.eyeSmoothing` | `0.03` | Smoothing used for eye adaptation to changing darkness levels. |
| `client.enterThreshold` | `0.6` | Darkness threshold at which the player is considered to have entered darkness. |
| `client.graceTicks` | `80` | Grace period after leaving darkness before some effects fully return. |
| `client.darknessMaxAlpha` | `220` | Maximum opacity of the darkness overlay. |
| `client.darknessFadeSpeed` | `0.08` | Fade speed of the darkness overlay. |
| `client.darknessVignetteEnabled` | `false` | Enables or disables the screen-edge darkness vignette. |
| `client.darknessVignetteMaxAlpha` | `90` | Maximum opacity of the darkness vignette. |
| `client.darknessVignetteSize` | `0.18` | Size or spread of the darkness vignette effect. |

---

## Client: light sampling

| Setting | Default | Meaning |
|---|---:|---|
| `client.samples` | `6` | Number of light samples used to evaluate local darkness. |
| `client.sampleStart` | `1.5` | Starting distance for the first light sample. |
| `client.sampleStep` | `1.8` | Distance between individual light samples. |
| `client.blockCurve` | `1.3` | Curve used to control how block light affects darkness calculation. |
| `client.skyCurve` | `1.4` | Curve used to control how sky light affects darkness calculation. |
| `client.localSmoothing` | `0.02` | Smoothing applied to the local darkness value. |

---

## Client: heartbeat and audio

| Setting | Default | Meaning |
|---|---:|---|
| `client.heartbeatEnabled` | `true` | Enables or disables heartbeat audio in darkness. |
| `client.skySafeThreshold` | `10` | Sky light level above which the area is considered safe enough from darkness. |
| `client.heartbeatVolume` | `0.8` | Volume of the heartbeat sound. |
| `client.heartbeatPitch` | `1.0` | Pitch of the heartbeat sound. |
| `client.calmDown.enabled` | `true` | Enables the calm-down audio effect after leaving darkness. |
| `client.calmDown.fadeTicks` | `40` | Duration of the calm-down fade effect in ticks. |
| `client.calmDown.volume` | `0.6` | Volume of the calm-down sound. |
| `client.calmDown.pitchMin` | `0.9` | Minimum pitch of the calm-down sound. |
| `client.calmDown.pitchRand` | `0.2` | Random pitch variation applied to the calm-down sound. |
| `client.audio.volumeMultiplier` | `1.0` | Global volume multiplier for Darkness & Atmosphere sounds. |
| `client.audio.delayMultiplier` | `1.0` | Global delay multiplier for Darkness & Atmosphere sounds. |
| `client.showTorchChargeHud` | `true` | Shows the Eroded Torch charge HUD when applicable. |