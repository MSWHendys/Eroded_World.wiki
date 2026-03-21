# ⚙️ Configuration Guide

Eroded World is highly customizable. After the first run, all configuration files are generated in the `/config/ErodedWorld/` folder. You can edit these files manually or use the **Cloth Config API** menu in-game.

---

## ⚡ Energy & Stamina (`energy.json`)
Controls the core resource of the mod.

- `maxEnergy`: The total energy a player can have (Default: `100`).
- `passiveRegenEnabled`: Whether energy restores over time (Default: `true`).
- `regenIntervalSeconds`: How many seconds between each energy point gain.
- `blockWorkAtZero`: If `true`, players cannot mine or craft when energy is 0.
- `fatigueWhenExhausted`: Applies the Mining Fatigue effect when energy is low.
- `collapseDelayMs`: Duration (in ms) a player must wait after reaching 0 energy before recovery starts.

---

## ⛏ Territory & Ecosystem (`territory.json`)
Controls how the world reacts to player activity.

### Environmental Collapse
- `caveCollapseEnabled`: Enables/disables cave-ins.
- `miningThreshold`: The `miningScore` required in a 3x3 chunk area to trigger a collapse (Default: `150`).
- `collapseMaxY`: The maximum height where collapses can occur (Default: `50`).
- `stabilizerRadius`: Distance at which "Stabilizer" blocks prevent a collapse.

### Ecosystem Decay
- `ecosystemEnabled`: Enables/disables grass and leaf decay.
- `grassDegradeChance`: Probability of grass turning into dirt in high-threat areas.
- `ecosystemDegradeThreatThreshold`: The threat level (0.0 to 1.0) required for decay to start.

### Mob Spawning
- `mobSpawnControlEnabled`: Enables custom "Eroded" monster spawning.
- `mobMaxHp`: Maximum health scaling for mutated monsters (Default: `40.0`).
- `spawnProtectionRadius`: Distance around world spawn where monsters cannot spawn or target players.

---

## 🛠 Crafting & Quality (`crafting.json`)
Determines how energy affects items.

- `energyCostEnabled`: Whether crafting consumes energy.
- `minimumCraftCost`: The lowest possible energy cost for any recipe.
- `qualityPoorToStandard`: The skill/score threshold to move from Poor to Standard quality.
- `qualityStandardToExcellent`: The threshold required to craft Excellent items.
- `poorDurabilityMultiplier`: Durability multiplier for Poor items (Default: `0.65`).
- `excellentDurabilityMultiplier`: Durability multiplier for Excellent items (Default: `1.4`).

---

## 🌑 Darkness & Heartbeat (`darkness.json`)
Fine-tune the atmosphere and the "Light Eater" mechanics.

- `visualDarknessEnabled`: Enables/disables the black screen overlay.
- `darknessMaxAlpha`: The maximum opacity of the darkness (0-255).
- `eyeSmoothing`: How fast the eye adapts to darkness (lower is slower).
- `heartbeatEnabled`: Toggles the warden heartbeat sound in danger.
- `threatRequired`: The threat level required for mutated mobs to start extinguishing lights (Default: `0.6`).
- `lightEaterRadius`: How far mutated mobs look for torches to extinguish.

---

## 💀 Death System (`death.json`)
Configures what happens when a player dies.

- `protectionTicks`: Duration of the "Return Compass" life.
- `chestProtectionTicks`: How long a Death Chest remains locked for other players.
- `distanceBased`: If `true`, protection time scales based on the distance from the respawn point.
- `minMinutes` / `maxMinutes`: The bounds for the dynamic protection timer.

---

## ⚔️ Combat & Movement (`combat.json`)
Settings for tactical movement.

### Dodge (Double-W)
- `dodgeEnabled`: Enables/disables the directional dodge.
- `cooldownTicks`: Ticks between allowed dodges (Default: `60`).
- `energyCost`: Energy consumed per dodge (Default: `15`).

### Sprint
- `sprintDrainEnabled`: Whether sprinting consumes energy.
- `energyPerInterval`: Amount of energy lost per interval while sprinting.

---

## 📦 Loot (`loot.json`)
Configure the 50% chance "Eroded Loot" system.

- `erodedLootChance`: Probability (0.0 to 1.0) that a natural chest becomes an "Eroded" chest.
- `maxItemsPerChest`: Maximum number of items the generator can add.
- `loot`: A list of items, their weight, and possible quality tiers.

---

## 🔄 Applying Changes
To apply changes without restarting the server, use:
`/eroded reload`