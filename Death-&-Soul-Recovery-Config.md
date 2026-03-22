# 🧭 Death & Soul Recovery Config (`death.json`)

This configuration defines what happens after a player's demise. It controls the behavior of the **Death Compass**, the protection duration of **Death Chests**, and the visual properties of the **Death Hologram**.

---

## 💻 Technical Implementation
For developers, here is the structure of the `DeathConfig` class with translated documentation.

<details>
<summary>🔎 Click to show Java Class Structure</summary>

```java
package cz.mcsworld.eroded.config.death;

import me.shedaniel.autoconfig.AutoConfig;
import me.shedaniel.autoconfig.ConfigData;
import me.shedaniel.autoconfig.annotation.Config;
import me.shedaniel.autoconfig.annotation.ConfigEntry;

@Config(name = "ErodedWorld/death")
public class DeathConfig implements ConfigData {

    public static DeathConfig get() {
        return AutoConfig
                .getConfigHolder(DeathConfig.class)
                .getConfig();
    }

    @ConfigEntry.Gui.CollapsibleObject
    public Compass compass = new Compass();

    public static class Compass {

        @ConfigEntry.Gui.CollapsibleObject
        public Heartbeat heartbeat = new Heartbeat();

        @ConfigEntry.Gui.CollapsibleObject
        public Stress stress = new Stress();

        @ConfigEntry.Gui.CollapsibleObject
        public Client client = new Client();

        public static class Heartbeat {

            @ConfigEntry.Gui.Tooltip
            // Minimum interval between compass heartbeats (in ticks)
            public int minInterval = 40;

            @ConfigEntry.Gui.Tooltip
            // Maximum interval between compass heartbeats (in ticks)
            public int maxInterval = 120;

            @ConfigEntry.Gui.Tooltip
            // Radius around the death point to clean up dropped items
            public double dropCleanupRadius = 2.5;
        }

        public static class Stress {

            @ConfigEntry.Gui.Tooltip
            // Distance where the compass starts "stressing" (heartbeat speeds up)
            public double minDistance = 8.0;

            @ConfigEntry.Gui.Tooltip
            // Maximum distance for stress calculation
            public double maxDistance = 128.0;
        }

        public static class Client {

            @ConfigEntry.Gui.Tooltip
            // Client-side cooldown for the heartbeat sound effect
            public int heartbeatCooldown = 100;
        }
    }

    @ConfigEntry.Gui.CollapsibleObject
    public Chest chest = new Chest();

    public static class Chest {

        @ConfigEntry.Gui.Tooltip
        // Base protection duration for the Death Chest (in ticks)
        public int protectionTicks = 6000;
    }

    @ConfigEntry.Gui.CollapsibleObject
    public Hologram hologram = new Hologram();

    public static class Hologram {

        @ConfigEntry.Gui.Tooltip
        // How fast the floating head hologram rotates
        public float rotationSpeed = 3.0f;

        @ConfigEntry.Gui.Tooltip
        // How fast the hologram floats up and down
        public float bobbingSpeed = 0.1f;

        @ConfigEntry.Gui.Tooltip
        // The vertical range of the floating animation
        public float bobbingAmplitude = 0.05f;
    }

    @ConfigEntry.Gui.CollapsibleObject
    public Protection protection = new Protection();

    public static class Protection {

        @ConfigEntry.Gui.Tooltip
        // Protection time scales based on distance from spawn/bed
        public boolean distanceBased = true;

        @ConfigEntry.Gui.Tooltip
        // Minimum protection time in minutes
        public int minMinutes = 3;

        @ConfigEntry.Gui.Tooltip
        // Maximum protection time in minutes
        public int maxMinutes = 20;

        @ConfigEntry.Gui.Tooltip
        // How many minutes of protection are added per block of distance
        public double minutesPerBlock = 0.01;

        @ConfigEntry.Gui.Tooltip
        // Use World Spawn for distance calculation if player has no bed
        public boolean useSpawnIfNoBed = true;
    }
}
```
</details>

---

## 🧭 Soulbound Compass (`compass`)
The Death Compass is a specialized tool that guides you back to your remains. It features a dynamic "heartbeat" sound that intensifies as you get closer to your death site.

* **Heartbeat Logic**: 
    * The interval between pulses automatically shortens from `maxInterval` to `minInterval` based on your proximity.
    * **`dropCleanupRadius`**: When the Death Chest is created, it automatically cleans up loose items on the ground within this radius to prevent lag and ensure no items are lost outside the chest.
* **Stress Levels**: Defines the distance range (`minDistance` to `maxDistance`) where the player starts to feel the "stress" (faster heartbeat) of being near their lost soul.

---

## 📦 Death Chest & Protection (`chest` & `protection`)
When you die, your inventory is safely tucked away in a protected container.

* **`protectionTicks`**: The base duration (in ticks) for which the chest is locked to everyone except the owner.
* **Dynamic Protection System**:
    * If **`distanceBased`** is enabled, the mod calculates how far you have to travel from your respawn point (bed or world spawn) to get your items back.
    * **`minutesPerBlock`**: Adds extra time for long journeys (Default: `0.01` min/block). 
    * The total protection time is always strictly capped between **`minMinutes`** and **`maxMinutes`**.

---

## ☁️ Visuals (`hologram`)
Settings for the floating soul hologram that marks your exact death location.

* **`rotationSpeed`**: Controls the speed of the Y-axis rotation of the soul hologram.
* **`bobbingSpeed` & `amplitude`**: Adjusts the smooth floating (up and down) animation to make the death site easily visible even from a distance or through obstacles.

---

> [!IMPORTANT]
> **Compass Navigation:** The Death Compass is fully dimension-aware. If you die in the Nether and respawn in the Overworld, the compass will point to the **Portal** you last used until you reach the correct dimension.

> [!TIP]
> **Server Admin Tip:** If your server has a very large map (e.g., a 10k x 10k border), consider increasing `maxMinutes` to `30` or `40` to give players a fair chance to retrieve their items from thousands of blocks away.
