# ⚡ Energy & Stamina Config (`energy.json`)

The Energy system is the core mechanic of **Eroded World**. Every physical action consumes this resource, and its depletion leads to various levels of fatigue or total collapse. This config is split into **Server** (gameplay logic) and **Client** (visual HUD) sections.

---

## 💻 Technical Implementation
For developers, here is the structure of the `EnergyConfig` class with translated documentation and tooltips.

<details>
<summary>🔎 Click to show Java Class Structure</summary>

```java
package cz.mcsworld.eroded.config.energy;

import me.shedaniel.autoconfig.AutoConfig;
import me.shedaniel.autoconfig.ConfigData;
import me.shedaniel.autoconfig.annotation.Config;
import me.shedaniel.autoconfig.annotation.ConfigEntry;

@Config(name = "ErodedWorld/energy")
public class EnergyConfig implements ConfigData {

    @ConfigEntry.Gui.CollapsibleObject
    public Server server = new Server();

    @ConfigEntry.Gui.CollapsibleObject
    public Client client = new Client();

    public static EnergyConfig get() {
        return AutoConfig
                .getConfigHolder(EnergyConfig.class)
                .getConfig();
    }

    public static class Server {

        @ConfigEntry.Gui.Tooltip
        // Global toggle for the entire ENERGY system
        public boolean enabled = true;

        /* ---------- CATEGORIES ---------- */

        @ConfigEntry.Gui.CollapsibleObject
        public Core core = new Core();
        
        @ConfigEntry.Gui.CollapsibleObject
        public Regen regen = new Regen();

        @ConfigEntry.Gui.CollapsibleObject
        public Sleep sleep = new Sleep();
        
        @ConfigEntry.Gui.CollapsibleObject
        public Food food = new Food();

        @ConfigEntry.Gui.CollapsibleObject
        public Collapse collapse = new Collapse();
        
        @ConfigEntry.Gui.CollapsibleObject
        public Warnings warnings = new Warnings();

        @ConfigEntry.Gui.CollapsibleObject
        public Thresholds thresholds = new Thresholds();
        
        @ConfigEntry.Gui.CollapsibleObject
        public HudThresholds hudThresholds = new HudThresholds();

        @ConfigEntry.Gui.Tooltip 
        // Apply Mining Fatigue effect when the player is EXHAUSTED
        public boolean fatigueWhenExhausted = true;

        public static class Core {

            @ConfigEntry.Gui.Tooltip 
            // Maximum energy capacity for the player
            public int maxEnergy = 100;

            @ConfigEntry.Gui.Tooltip 
            // Amount of energy represented by one HUD segment
            public int energyPerSegment = 1;

            @ConfigEntry.Gui.Tooltip 
            // Disables mining/interaction if energy reaches 0
            public boolean blockWorkAtZero = true;

            @ConfigEntry.Gui.Tooltip 
            // Energy cost for mining a single block
            public float miningCost = 0.001f;
        }

        public static class Regen {

            @ConfigEntry.Gui.Tooltip 
            // Enable passive energy regeneration over time
            public boolean passiveRegenEnabled = true;

            @ConfigEntry.Gui.Tooltip 
            // Interval for passive regeneration (in seconds)
            public int regenIntervalSeconds = 15;
        }

        public static class Sleep {

            @ConfigEntry.Gui.Tooltip 
            // Sleeping in a bed restores energy to 100%
            public boolean sleepRestoresFull = true;
        }

        public static class Food {

            @ConfigEntry.Gui.Tooltip
            public int snackRestore = 2;

            @ConfigEntry.Gui.Tooltip
            public int simpleRestore = 5;

            @ConfigEntry.Gui.Tooltip
            public int bowlRestore = 15;

            @ConfigEntry.Gui.Tooltip
            public int feastRestore = 30;
        }

        public static class Collapse {

            @ConfigEntry.Gui.Tooltip 
            // Delay (in ms) before energy starts regenerating after a total collapse
            public int collapseDelayMs = 5000;
        }

        public static class Warnings {

            @ConfigEntry.Gui.Tooltip 
            // Enable action bar warnings for low energy
            public boolean warningsEnabled = true;

            @ConfigEntry.Gui.Tooltip 
            // Cooldown between low energy warnings (in ms)
            public int warningCooldownMs = 1500;
        }

        public static class Thresholds {

            @ConfigEntry.Gui.Tooltip 
            // % or less = EMPTY state (Default: 1%)
            public float emptyPercent = 1f;

            @ConfigEntry.Gui.Tooltip 
            // % or less = EXHAUSTED state (Default: 25%)
            public float exhaustedPercent = 25f;

            @ConfigEntry.Gui.Tooltip 
            // % or less = TIRED state (Default: 51%)
            public float tiredPercent = 51f;
        }

        public static class HudThresholds {

            @ConfigEntry.Gui.Tooltip 
            // % threshold for GREEN color (Default: 51%)
            public float greenFromPercent = 51f;

            @ConfigEntry.Gui.Tooltip 
            // % threshold for YELLOW color (Default: 35%)
            public float yellowFromPercent = 35f;

            @ConfigEntry.Gui.Tooltip 
            // % threshold for ORANGE color (Default: 25%)
            public float orangeFromPercent = 25f;

            @ConfigEntry.Gui.Tooltip 
            // % threshold where the leading icon starts blinking (Default: 20%)
            public float blinkBelowPercent = 20f;
        }
    }

    public static class Client {

        @ConfigEntry.Gui.CollapsibleObject
        public Hud hud = new Hud();

        public static class Hud {

            @ConfigEntry.Gui.Tooltip 
            // Toggle the Energy HUD visibility
            public boolean energyHudEnabled = true;

            @ConfigEntry.Gui.Tooltip 
            // Show the HUD even when energy is at 100%
            public boolean showHudWhenFull = false;

            @ConfigEntry.Gui.Tooltip 
            // Number of segments (flashes/bolts) to display
            public int numberEnergyFlashes = 10;

            @ConfigEntry.Gui.Tooltip 
            // Position of the HUD on the screen
            public EnergyHudPosition hudPosition = EnergyHudPosition.LEFT_DOWN;

            @ConfigEntry.Gui.Tooltip
            public int hudMargin = 6;

            @ConfigEntry.Gui.Tooltip
            public int posIconHUD_Y = 15;

            @ConfigEntry.Gui.Tooltip
            public int posTextHUD_Y = 40;

            @ConfigEntry.Gui.Tooltip 
            // Duration (in ticks) for warning message display
            public int warningMessageTime = 60;
        }
    }
}
```
</details>

---

## 🖥️ Server Settings (`server`)
These settings directly affect gameplay mechanics, survival difficulty, and player progression.

### ⚡ Core Mechanics (`core`)
- **`maxEnergy`**: Sets the baseline for how much energy a player can store. (Default: `100`)
- **`blockWorkAtZero`**: If enabled, the player becomes physically unable to mine, interact, or use tools when energy is completely depleted.

### 🍎 Restoration (`food` & `sleep`)
Energy restoration is categorized into tiers based on the type of food consumed:
- **Snack** (e.g., Apple, Berries): restores **2** energy.
- **Simple** (e.g., Cooked Meat, Bread): restores **5** energy.
- **Bowl** (e.g., Stews, Soups): restores **15** energy.
- **Feast** (e.g., Golden Apple, Cake): restores **30** energy.
- **`sleepRestoresFull`**: Determines if a single night's rest in a bed completely refills the energy bar to 100%.

### 📉 Fatigue Thresholds (`thresholds`)
Defines the energy percentages at which the player transitions between different physical states:
- **Tired**: Performance remains normal, but the HUD color changes to indicate initial fatigue.
- **Exhausted**: Triggers the **Mining Fatigue** effect and completely disables the ability to sprint.
- **Empty**: The player collapses. Movement is severely limited until the `collapseDelayMs` expires and recovery begins.

---

## 🎨 Client & HUD Settings (`client`)
Customization options for the visual representation of the energy bar on the player's screen.

### 📍 HUD Positioning
- **`hudPosition`**: Allows you to move the bar to different screen corners (e.g., `LEFT_DOWN`, `RIGHT_UP`) to avoid overlapping with other mods or mini-maps.
- **`hudMargin`** & **`posIconHUD_Y`**: Provide pixel-perfect alignment for the icons and text.

### ✨ Dynamic HUD
- **`showHudWhenFull`**: If set to `false`, the HUD automatically fades out when you are fully rested to keep the UI clean.
- **Blinking Effects**: The leading icon (lightning bolt) will start blinking once energy drops below the `blinkBelowPercent` threshold.

---

> [!WARNING]
> **Gameplay Impact:** Setting `blockWorkAtZero` to `true` significantly increases difficulty. Players must always carry food to avoid being stranded deep in caves without the ability to mine their way out!

> [!TIP]
> **Color Customization:** You can adjust `hudThresholds` to change exactly when the bar turns from Green to Yellow or Orange, giving players an earlier or later warning of impending exhaustion.
