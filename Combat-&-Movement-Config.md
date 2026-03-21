# ⚔️ Combat & Movement Config (`combat.json`)

This configuration handles tactical movement, including the double-tap dodge mechanic and energy consumption during sprinting.

<details>
<summary>🔎 Click to show Java Class Structure</summary>

```java

package cz.mcsworld.eroded.config.combat;

import me.shedaniel.autoconfig.AutoConfig;
import me.shedaniel.autoconfig.ConfigData;
import me.shedaniel.autoconfig.annotation.Config;
import me.shedaniel.autoconfig.annotation.ConfigEntry;

@Config(name = "ErodedWorld/combat")
public class CombatConfig implements ConfigData {

    public static CombatConfig get() {
        return AutoConfig
                .getConfigHolder(CombatConfig.class)
                .getConfig();
    }

    /* --------------------------------------------------------
       GLOBAL
     -------------------------------------------------------- */

    @ConfigEntry.Gui.Tooltip
    // Enables or disables the entire combat system (dodge + sprint energy)
    public boolean enabled = true;

    @ConfigEntry.Gui.Tooltip
    // Enables debug logging for the combat system (development/debugging)
    public boolean debug = false;

    /* --------------------------------------------------------
       DODGE
     -------------------------------------------------------- */

    @ConfigEntry.Gui.CollapsibleObject
    public Dodge dodge = new Dodge();

    public static class Dodge {

        @ConfigEntry.Gui.Tooltip
        // Enables or disables the dodge mechanic
        public boolean enabled = true;

        @ConfigEntry.Gui.Tooltip
        // Cooldown between dodges (in ticks, 20 ticks = 1 second)
        public int cooldownTicks = 60;

        @ConfigEntry.Gui.Tooltip
        // Energy cost per dodge
        public int energyCost = 15;

        @ConfigEntry.Gui.Tooltip
        // Maximum dodge distance (in blocks)
        public double maxDistance = 2.8;

        @ConfigEntry.Gui.Tooltip
        // Collision check step size during dodge (smaller value = more precise but more intensive)
        public double stepSize = 0.25;

        @ConfigEntry.Gui.Tooltip
        // Allow dodging backwards
        public boolean allowBackward = true;

        @ConfigEntry.Gui.Tooltip
        // Allow dodging sideways
        public boolean allowSideways = true;
    }

    /* --------------------------------------------------------
       SPRINT
     -------------------------------------------------------- */

    @ConfigEntry.Gui.CollapsibleObject
    public Sprint sprint = new Sprint();

    public static class Sprint {

        @ConfigEntry.Gui.Tooltip
        // Enables or disables energy consumption while sprinting
        public boolean enabled = true;

        @ConfigEntry.Gui.Tooltip
        // Energy consumption interval during sprint (in ticks)
        public int drainIntervalTicks = 10;

        @ConfigEntry.Gui.Tooltip
        // Amount of energy consumed per sprint interval
        public int energyPerInterval = 1;

        @ConfigEntry.Gui.Tooltip
        // Minimum energy required to start or maintain a sprint
        public int minEnergyToSprint = 2;

        @ConfigEntry.Gui.Tooltip
        // Automatically stop sprinting when energy is depleted
        public boolean stopSprintWhenEmpty = true;
    }
}

```
</details>


## 🔴 Global Settings
- `enabled`: Toggle the entire combat system (Dodge + Sprint energy) on or off. (Default: `true`)
- `debug`: Enables debug logs in the console for combat-related events. (Default: `false`)

---

## 🏃 Dodge Settings (`dodge`)
Settings for the "Double-W" (and other directions) dodge mechanic.

- `enabled`: Enables/disables the dodge ability.
- `cooldownTicks`: The cooldown between dodges in ticks (20 ticks = 1 second). (Default: `60`)
- `energyCost`: How much energy is consumed per dodge. (Default: `15`)
- `maxDistance`: The maximum distance (in blocks) the player travels during a dodge. (Default: `2.8`)
- `stepSize`: Collision check precision. Smaller values are more accurate but slightly more CPU intensive. (Default: `0.25`)
- `allowBackward`: If `true`, players can dodge backward by double-tapping **S**.
- `allowSideways`: If `true`, players can dodge sideways by double-tapping **A** or **D**.

---

## ⚡ Sprint Settings (`sprint`)
Controls how sprinting interacts with the energy system.

- `enabled`: If `true`, sprinting will actively consume energy.
- `drainIntervalTicks`: How often energy is drained while sprinting (in ticks). (Default: `10`)
- `energyPerInterval`: The amount of energy consumed per each drain interval. (Default: `1`)
- `minEnergyToSprint`: The minimum energy required to start or maintain a sprint. (Default: `2`)
- `stopSprintWhenEmpty`: Automatically forces the player to stop sprinting when energy hits zero. (Default: `true`)

---

### 💡 Pro-Tip for Combat Balancing
If you want a more fast-paced game, decrease `cooldownTicks` to `40` and `energyCost` to `10`. For a more hardcore, tactical experience, increase `energyCost` to `25` so players must choose their dodges wisely.
