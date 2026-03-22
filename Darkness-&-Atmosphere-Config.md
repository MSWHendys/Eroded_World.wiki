# 🌑 Darkness & Atmosphere Config (`darkness.json`)

This configuration controls the "True Darkness" system, the atmospheric heartbeat sounds, and how mutated mobs interact with light sources. It is divided into **Server** (logic/AI) and **Client** (visuals/audio) sections.

---

## 💻 Technical Implementation
For developers, here is the structure of the `DarknessConfigs` class with translated documentation.

<details>
<summary>🔎 Click to show Java Class Structure</summary>

```java
package cz.mcsworld.eroded.config.darkness;

import me.shedaniel.autoconfig.AutoConfig;
import me.shedaniel.autoconfig.ConfigData;
import me.shedaniel.autoconfig.annotation.Config;
import me.shedaniel.autoconfig.annotation.ConfigEntry;

@Config(name = "ErodedWorld/darkness")
public class DarknessConfigs implements ConfigData {
    public static DarknessConfigs get() {
        return AutoConfig
                .getConfigHolder(DarknessConfigs.class)
                .getConfig();
    }

    // =========================================================
    // GLOBAL
    // =========================================================

    @ConfigEntry.Gui.Tooltip
    // Main toggle for the entire Darkness system
    public boolean enabled = true;

    @ConfigEntry.Gui.CollapsibleObject
    public Server server = new Server();

    @ConfigEntry.Gui.CollapsibleObject
    public Client client = new Client();


    // =========================================================
    // SERVER SECTION (Authority & Logic)
    // =========================================================
    public static class Server {

        @ConfigEntry.Gui.Tooltip
        // Mobs will actively try to avoid bright light sources
        public boolean mobLightFearEnabled = true;

        @ConfigEntry.Gui.Tooltip
        // Light level at which mobs start to feel "Fear"
        public int fearLightThreshold = 4;

        @ConfigEntry.Gui.Tooltip
        // Light level that completely suppresses mob spawning/activity
        public int suppressLightThreshold = 7;

        @ConfigEntry.Gui.Tooltip
        // How far mobs look for light sources to avoid or extinguish
        public int lightSearchRadius = 8;

        @ConfigEntry.Gui.Tooltip
        // Cooldown in ticks before a mob can react to light again
        public int postLightCooldownTicks = 12;

        @ConfigEntry.Gui.Tooltip
        // Number of stages for the light flickering effect
        public int flickerStages = 3;


        // ---------- Light Eater ----------

        @ConfigEntry.Gui.Tooltip
        // Mutated mobs can extinguish torches and other light sources
        public boolean lightEaterEnabled = true;

        @ConfigEntry.Gui.Tooltip
        // How often (in ticks) mobs check for lights to eat
        public int lightEaterCheckInterval = 40;

        @ConfigEntry.Gui.Tooltip
        // Distance from which a mob can extinguish a light
        public int lightEaterRadius = 2;

        @ConfigEntry.Gui.Tooltip
        // Maximum light sources extinguished per tick (server performance)
        public int maxLightActionsPerTick = 6;

        @ConfigEntry.Gui.Tooltip
        // Local threat level required for mobs to become Light Eaters
        public float threatRequired = 0.6f;


        // ---------- AI ----------

        @ConfigEntry.Gui.Tooltip
        // Movement speed multiplier when a mob is escaping from light
        public double escapeSpeed = 1.2;

        @ConfigEntry.Gui.Tooltip
        // Distance a mob tries to maintain from light sources
        public int escapeDistance = 5;
    }


    // =========================================================
    // CLIENT SECTION (Visuals & Audio)
    // =========================================================
    public static class Client {

        @ConfigEntry.Gui.Tooltip
        // Enables the black overlay during absolute darkness
        public boolean visualDarknessEnabled = true;

        @ConfigEntry.Gui.Tooltip
        // Speed at which the darkness overlay fades in/out
        public float fadeSpeed = 0.015f;

        @ConfigEntry.Gui.Tooltip
        // Eye adaptation speed when moving between light and dark
        public float eyeSmoothing = 0.03f;

        @ConfigEntry.Gui.Tooltip
        // Light threshold to trigger the darkness overlay
        public float enterThreshold = 0.6f;

        @ConfigEntry.Gui.Tooltip
        // Grace period (in ticks) before darkness fully engulfs the player
        public int graceTicks = 80;


        // ---------- Local Sampling ----------

        @ConfigEntry.Gui.Tooltip
        // Precision of light sampling around the player
        public int samples = 6;

        @ConfigEntry.Gui.Tooltip
        public double sampleStart = 1.5;

        @ConfigEntry.Gui.Tooltip
        public double sampleStep = 1.8;

        @ConfigEntry.Gui.Tooltip
        // Mathematical curve for block-light influence
        public double blockCurve = 1.3;

        @ConfigEntry.Gui.Tooltip
        // Mathematical curve for sky-light influence
        public double skyCurve = 1.4;

        @ConfigEntry.Gui.Tooltip
        // Smoothness of local light transitions
        public float localSmoothing = 0.02f;


        // ---------- Heartbeat ----------

        @ConfigEntry.Gui.Tooltip
        // Enables the Warden-style heartbeat sound in danger
        public boolean heartbeatEnabled = true;

        @ConfigEntry.Gui.Tooltip
        // Sky light level considered "Safe" from heartbeat sounds
        public int skySafeThreshold = 10;

        @ConfigEntry.Gui.Tooltip
        // Volume of the heartbeat effect
        public float heartbeatVolume = 0.8f;

        @ConfigEntry.Gui.Tooltip
        // Pitch of the heartbeat effect
        public float heartbeatPitch = 1.0f;

        @ConfigEntry.Gui.CollapsibleObject
        public CalmDown calmDown = new CalmDown();

        public static class CalmDown {

            @ConfigEntry.Gui.Tooltip
            // Enables the "Calm Down" sound after leaving danger
            public boolean enabled = true;

            @ConfigEntry.Gui.Tooltip
            public int fadeTicks = 40;

            @ConfigEntry.Gui.Tooltip
            public float volume = 0.6f;

            @ConfigEntry.Gui.Tooltip
            public float pitchMin = 0.9f;

            @ConfigEntry.Gui.Tooltip
            public float pitchRand = 0.2f;
        }

        @ConfigEntry.Gui.Tooltip
        // Maximum opacity of the darkness overlay (0-255)
        public int darknessMaxAlpha = 220;

        @ConfigEntry.Gui.Tooltip
        public float darknessFadeSpeed = 0.08f;

        @ConfigEntry.Gui.Tooltip
        // Enables a subtle vignette effect during darkness
        public boolean darknessVignetteEnabled = false;

        @ConfigEntry.Gui.Tooltip
        public int darknessVignetteMaxAlpha = 90;

        @ConfigEntry.Gui.Tooltip
        public float darknessVignetteSize = 0.18f;

        @ConfigEntry.Gui.CollapsibleObject
        public AudioTuning audio = new AudioTuning();

        public static class AudioTuning {

            @ConfigEntry.Gui.Tooltip
            // Global volume multiplier for darkness audio (0.2 - 1.0)
            public float volumeMultiplier = 1.0f;

            @ConfigEntry.Gui.Tooltip
            // Frequency multiplier for the heartbeat pulse (0.5 - 2.0)
            public float delayMultiplier = 1.0f;
        }
    }
}
```
</details>

---

## 🔴 Global Settings
- **`enabled`**: The master switch for the entire module. If disabled, all custom darkness visuals, heartbeat sounds, and mob light-fear AI are completely deactivated.

---

## 🖥️ Server Logic (`server`)
Controls the AI behavior and how mutated mobs interact with the light-starved world.

* **Mob Light Fear**: When enabled, standard hostile mobs (Zombies, Skeletons, etc.) will actively try to stay away from torches and other light sources.
    * **`fearLightThreshold`**: The specific light level that triggers a mob's "escape" AI (Default: `4`).
* **Light Eaters**: Special mutated mobs (Eroded or Apocalypse variants) will hunt down and extinguish your light sources.
    * **`threatRequired`**: Mobs only start extinguishing lights when the local Threat level reaches this value (Default: `0.6`).
    * **`lightEaterRadius`**: How close a mob needs to be to "eat" a torch or lantern (Default: `2` blocks).

---

## 🎨 Client Visuals (`client`)
Fine-tune the "True Darkness" experience, eye adaptation, and atmospheric effects.

### 🌑 True Darkness Overlay
* **`darknessMaxAlpha`**: Defines the maximum opacity of the darkness. 
    * `255`: Absolute pitch black (zero visibility).
    * `220`: (Default) Allows for extremely faint outlines of blocks.
* **`eyeSmoothing`**: Adjusts the speed of eye adaptation (how fast your vision adjusts when moving from a bright torch-lit room into a pitch-black cave).

### 💓 Heartbeat & Audio
* **`heartbeatEnabled`**: Toggles the rhythmic atmospheric sound that plays when the player is engulfed in total darkness.
* **`skySafeThreshold`**: Prevents the heartbeat from playing if the sky light is above this value (e.g., during daytime or clear nights).
* **Audio Tuning**:
    * **`delayMultiplier`**: Adjusts the tempo of the heartbeat pulse. Higher values result in a slower, more suspenseful pulse.

---

> [!CAUTION]
> **Performance Note:** Setting `samples` in the Client section higher than `12` may impact FPS on low-end machines, as it increases the mathematical precision of the light sampling every single frame.

> [!TIP]
> **Atmosphere Tip:** To achieve a true "Hardcore Horror" feel, set `darknessVignetteEnabled` to `true` and `darknessMaxAlpha` to `255`.
