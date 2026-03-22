# 🌍 Territory & Ecosystem Config (`territory.json`)

This configuration is the "brain" of **Eroded World**. It manages how the environment reacts to player activity, calculates the local **Threat Level**, controls cave collapses, and handles the protection of the starting spawn zone.

---

## 💻 Technical Implementation
For developers, here is the structure of the `TerritoryConfig` class with fully translated technical documentation.

<details>
<summary>🔎 Click to show Java Class Structure</summary>

```java
package cz.mcsworld.eroded.config.territory;

import me.shedaniel.autoconfig.AutoConfig;
import me.shedaniel.autoconfig.ConfigData;
import me.shedaniel.autoconfig.annotation.Config;
import me.shedaniel.autoconfig.annotation.ConfigEntry;

@Config(name = "ErodedWorld/territory")
public class TerritoryConfig implements ConfigData {

    @ConfigEntry.Category("server")
    public Server server = new Server();

    public static TerritoryConfig get() {
        return AutoConfig.getConfigHolder(TerritoryConfig.class).getConfig();
    }

    public static class Server {

        @ConfigEntry.Gui.Tooltip
        // Global toggle for the Territory and Ecosystem system
        public boolean enabled = true;

        /* ===================== THREAT CALCULATION ================= */
        @ConfigEntry.Gui.Tooltip
        // Weight of mining activity in the local Threat Level calculation
        public float miningWeight = 0.40f;

        @ConfigEntry.Gui.Tooltip
        // Weight of pollution (furnaces, etc.) in the Threat Level calculation
        public float pollutionWeight = 0.50f;

        @ConfigEntry.Gui.Tooltip
        // Weight of deforestation (cutting trees) in the Threat Level calculation
        public float forestWeight = 0.40f;

        /* ==================== CAVE SYSTEM ================== */
        @ConfigEntry.Gui.Tooltip
        // Enables or disables random cave collapses
        public boolean caveCollapseEnabled = true;

        @ConfigEntry.Gui.Tooltip
        // Mining score threshold to start triggering collapses
        public int miningThreshold = 150;

        @ConfigEntry.Gui.Tooltip
        // Cooldown between collapses in the same area (ms)
        public long collapseCooldownMs = 20000;

        @ConfigEntry.Gui.Tooltip
        // Radius around a 'Stabilizer' block (e.g. Logs) that is safe from collapses
        public int stabilizerRadius = 4;

        @ConfigEntry.Gui.Tooltip
        // Collapses only occur below this Y level
        public int collapseMaxY = 50;

        @ConfigEntry.Gui.Tooltip
        // Base collapse chance at low threat
        public float collapseChanceLow = 0.01f;

        @ConfigEntry.Gui.Tooltip
        // Base collapse chance at medium threat
        public float collapseChanceMid = 0.03f;

        @ConfigEntry.Gui.Tooltip
        // Base collapse chance at high threat
        public float collapseChanceHigh = 0.08f;

        @ConfigEntry.Gui.Tooltip
        // Chance to spawn an "Eroded" mob during a collapse
        public float collapseMobSpawnChance = 0.20f;

        /* ===================== ECOSYSTEM ====================== */
        @ConfigEntry.Gui.Tooltip
        // Enables world degradation (grass dying, leaves falling)
        public boolean ecosystemEnabled = true;

        @ConfigEntry.Gui.Tooltip
        // Interval for ecosystem check cycles (in ticks)
        public int ecosystemIntervalTicks = 100;

        @ConfigEntry.Gui.Tooltip
        // Chance for grass to turn into dirt/podzol when threat is high
        public float grassDegradeChance = 0.20f;

        @ConfigEntry.Gui.Tooltip
        // Chance for dirt to turn back into grass when threat is low
        public float grassRegrowChance = 0.4f;

        @ConfigEntry.Gui.Tooltip
        // Chance for a block to stay permanently dead (podzol/coarse dirt)
        public float permanentScarChance = 0.05f;

        @ConfigEntry.Gui.Tooltip
        // How many blocks away from the player the ecosystem updates
        public int ecosystemVisibleRadiusBlocks = 32;

        @ConfigEntry.Gui.Tooltip
        // Threat threshold required to start degradation (Default: 60%)
        public float ecosystemDegradeThreatThreshold = 0.60f;

        @ConfigEntry.Gui.Tooltip
        // Threat threshold below which nature starts to recover
        public float ecosystemRegenThreatThreshold = 0.30f;

        /* =================== SPAWN SYSTEM ==================== */
        @ConfigEntry.Gui.Tooltip
        // Enables custom mob spawning based on threat
        public boolean mobSpawnControlEnabled = true;

        @ConfigEntry.Gui.Tooltip
        // Maximum HP for mutated mobs
        public double mobMaxHp = 40.0;

        @ConfigEntry.Gui.Tooltip
        // Max custom mobs per chunk
        public int mobMaxPerChunk = 3;

        @ConfigEntry.Gui.Tooltip
        // Distance from player required to spawn custom mobs
        public double spawnMinDistance = 16.0;

        /* =================== ENTITY BUFFS & TITLES ============== */
        @ConfigEntry.Gui.Tooltip
        // Mobs gain higher stats based on threat level
        public boolean mobBuffEnabled = true;

        @ConfigEntry.Gui.Tooltip
        // Threshold to start applying buffs (Default: 50%)
        public float mobBuffThreshold = 0.50f;

        @ConfigEntry.Gui.Tooltip
        public String titleLow = "Forsaken";
        @ConfigEntry.Gui.Tooltip
        public String titleMid = "Eroded";
        @ConfigEntry.Gui.Tooltip
        public String titleHigh = "Apocalypse";

        /* =================== SPAWN PROTECTION ==================== */
        @ConfigEntry.Gui.Tooltip
        // Enables protection for the starting world spawn area
        public boolean spawnProtectionEnabled = true;

        @ConfigEntry.Gui.Tooltip
        // Protected radius in blocks around spawn
        public int spawnProtectionRadius = 64;

        @ConfigEntry.Gui.Tooltip
        public boolean preventExplosions = true;

        @ConfigEntry.Gui.Tooltip
        public boolean preventBlockBreak = true;

        @ConfigEntry.Gui.Tooltip
        public boolean preventBlockPlace = true;

        @ConfigEntry.Gui.Tooltip
        // Allow Creative mode players to bypass protection
        public boolean bypassCreative = true;
    }
}

```
</details>

---

## 🌎 Threat & Ecosystem Logic
The system calculates a dynamic **Threat Level** for each 3x3 chunk area based on player actions and environmental impact.

* **Weights**: You can fine-tune how much `mining`, `pollution` (from furnaces/machinery), or `deforestation` (cutting trees) impacts the local environment.
* **Degradation**: When local Threat reaches **60%** (`ecosystemDegradeThreatThreshold`), nature begins to suffer—grass starts dying, and leaves will wither and fall.
* **Recovery**: Nature is resilient but slow. It only begins to heal and regrow once the Threat Level drops below **30%**.

---

## ⛏️ Cave Stability (`cave-system`)
Mining deep underground (below **Y=50**) is inherently unstable.

* **Mining Score**: Every block mined increases the area's instability. Once it hits the `miningThreshold`, structural collapses can trigger.
* **Stabilizers**: Any block tagged as a stabilizer (Default: **Wood Logs**) creates a reinforced safe zone with a radius of **4 blocks** where collapses cannot occur.
* **Mob Spawns**: Cave-ins are loud and violent. They have a **20%** chance to unearth hidden "Eroded" monsters.

---

## 👾 Mob Evolution (`spawn-system`)
As the world erodes and the Threat Level rises, the local inhabitants undergo a dark evolution.

* **Titles**: Mobs are tiered into **Forsaken**, **Eroded**, and **Apocalypse** variants based on local threat thresholds.
* **Buffs**: Once an area hits **50%** threat, mobs start gaining increased health (up to **40 HP**) and higher attack damage.

---

## 🛡️ Spawn Sovereignty (`spawn-protection`)
Protects the heart of your world and the initial entry point for all players.

* **`spawnProtectionRadius`**: Defines the total safe zone radius (Default: `64` blocks).
* **Prevention**: Within this zone, explosions are disabled, and regular players are prevented from breaking or placing blocks.
* **Bypass**: Server Operators (OP) and players in Creative mode automatically bypass these restrictions.

---

> [!CAUTION]
> **Performance Note:** The `ecosystemIntervalTicks` (Default: `100`) controls how often the world updates its visuals. Decreasing this value significantly might impact server performance on large maps with many active players.

> [!TIP]
> **Hardcore Tip:** To make the world feel truly dying and hopeless, increase `permanentScarChance` to `0.15`. This will make it much harder for nature to ever fully recover from player activity, leaving "scars" on the landscape.