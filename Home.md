# Eroded World Wiki

Welcome to the official documentation for **Eroded World**.

**Eroded World** is a hardcore survival overhaul for Minecraft Fabric where the world reacts to player activity.

> Darkness is not cosmetic.  
> Mining has consequences.  
> Energy defines your limits.

---

## Supported Minecraft Versions

Eroded World is available for multiple Minecraft versions through separate Fabric builds.

**Current listed mod release: 1.1.1**

| Minecraft | Eroded World | Java | Status |
|---|---|---|---|
| 1.21.6–1.21.8 | 1.1.1 | 21 | Supported |
| 1.21.9 | 1.1.1 | 21 | Supported |
| 1.21.10 | 1.1.1 | 21 | Supported |
| 1.21.11 | 1.1.1 | 21 | Supported |
| 26.1–26.1.2 | 1.1.1 | 25 | Supported |
| 26.2 | 1.1.1 | 25 | Supported |
| 26.3 | 1.1.1 | 25 | Supported |
| 26.4-snapshot-3 | 1.1.1 | 25 | **Experimental** |

**Requirements:** Fabric Loader and Fabric API compatible with the selected Minecraft version. The exact minimum versions depend on the build. **Cloth Config API is not required by Eroded World.**

Eroded World includes client and server components. For multiplayer, use matching compatible builds on the server and connecting clients.

> **Important:** Always select the correct download for your Minecraft version. Snapshot compatibility does not guarantee compatibility with the final stable release.

**Downloads:** [Modrinth](https://modrinth.com/mod/eroded-world) · [CurseForge](https://www.curseforge.com/minecraft/mc-mods/eroded-world)  
**Source code:** [Version branches](https://github.com/MSWHendys/Eroded_World/branches) · [Main repository](https://github.com/MSWHendys/Eroded_World)  
**Website:** [Eroded World](https://mcstoryworld.cz/eroded-world/)

---

## Start Here

New to Eroded World?

- [[Getting Started]]
- [[Core Systems]]
- [[Special Items & Blocks]]
- [[Commands]]
- [[Configuration Guide]]

---

## Main Gameplay Systems

### Energy & Stamina

Energy limits demanding physical actions such as:

- sprinting
- dodging
- mining
- crafting

Low Energy reduces mining performance, and reaching zero triggers a temporary Energy Collapse.

- [[Energy & Stamina]]
- [[Energy & Stamina Config]]

---

### Mining & Cave Collapse

The world remembers how heavily an area has been mined.

Deep mining can eventually cause Cave Collapses, while correctly placed tunnel stabilizers and the Warding Lamp can protect the player.

- [[Mining & Collapse]]
- [[Territory & Ecosystem Config]]

---

### Darkness & Atmosphere

Darkness is a survival mechanic.

The system includes:

- visual darkness
- heartbeat feedback
- dynamic light mechanics
- Eroded Torch
- Warding Lamp
- Light Eater behavior

- [[Darkness & Atmosphere]]
- [[Darkness & Atmosphere Config]]

---

### Environmental Territory

The world is divided into environmental Territory Cells that remember:

- mining
- pollution
- forestation
- `miningScore`
- local Threat

Player activity can increase danger, damage the ecosystem and influence Eroded mob encounters.

- [[Territory System]]
- [[Territory & Ecosystem Config]]

---

### Player Territory Claims

Player-built areas can be protected using:

- **Territory Anchor**
- **Territory Module**

Claims support:

- trusted players
- individual permissions
- connected Anchors
- protection against building, breaking and several environmental or automation actions

- [[Territory System]]
- [[Special Items & Blocks]]

---

### Crafting & Item Quality

Eroded World expands crafting with Energy costs, equipment Quality, **two active progression systems**, and workstation mechanics.

- **Crafting Growth (CG)** — Woodworking and Smelting continue to increase through crafting. They also affect Energy restored from food.
- **Material Mastery** — independent experience for different equipment materials, used to determine crafted equipment Quality.

Supported equipment can receive **Poor**, **Standard**, or **Excellent** Quality. Higher Quality improves maximum durability, while repairs can reduce the Quality of equipment.

- [[Crafting & Quality]]
- [[Crafting & Quality Config]]

---

### Material Mastery (introduced in 1.1.1)

Material Mastery tracks **wood, leather, stone, gold, iron, diamond, netherite and other materials** independently. Crafting supported equipment increases proficiency with its material and can improve the resulting Quality.

- The default Quality thresholds are **20** for Standard and **60** for Excellent, adjusted by input Quality.
- The crafting preview estimates the resulting equipment Quality.
- Netherite upgrades can preserve Standard or Excellent Quality depending on **Netherite Mastery**.
- Anvils and Grindstones have separate Quality and repair rules; Smithing Tables also interact with Material Mastery and Energy.
- Poor-quality equipment cannot be repaired under the applicable repair restrictions.

See [[Crafting & Quality]] for the verified 1.1.1 formulas and workstation behavior.

---

### Death & Recovery

Death creates a protected recovery objective.

The system includes:

- Death Chest
- Return Compass
- persistent recovery data
- death hologram
- Darkness Break
- Return Compass combat ability
- Respawn Protection
- post-death Energy penalty

- [[Death System]]
- [[Death & Soul Recovery Config]]

---

### Eroded Loot

Eligible world chests and barrels can receive additional Eroded World survival loot.

The system also supports administrator-created Eroded Loot Chests.

- [[Loot System Config]]
- [[Special Items & Blocks]]

---

### Combat & Movement

Eroded World integrates Energy with movement.

Current systems include:

- sprint Energy drain
- double-tap directional dodge
- configurable dodge cost
- configurable cooldown and distance

- [[Combat & Movement Config]]
- [[Energy & Stamina]]

---

## Configuration

Configuration files are stored in:

```text
config/ErodedWorld/
```

Current configuration files:

```text
combat.json
crafting.json
darkness.json
death.json
energy.json
loot.json
territory.json
```

The native configuration system includes:

- strict JSON validation
- semantic value validation
- transactional `/eroded reload`
- `.last-good` recovery snapshots
- invalid-config backups
- automatic additive migration of new config keys

Start here:

[[Configuration Guide]]

### Config References

- [[Energy & Stamina Config]]
- [[Crafting & Quality Config]]
- [[Darkness & Atmosphere Config]]
- [[Territory & Ecosystem Config]]
- [[Death & Soul Recovery Config]]
- [[Combat & Movement Config]]
- [[Loot System Config]]

---

## Administration

Main command:

```text
/eroded
```

Administrator tools include:

- configuration reload
- Energy control
- Eroded Loot Chest creation
- Territory Claim inspection and removal
- Environmental Territory diagnostics

See:

[[Commands]]

---

## Special Items & Blocks

Eroded World currently includes:

| Item / Block | Purpose |
|---|---|
| **Energy Drink** | Fully restores Energy |
| **Energy Stabilizer** | Temporarily prevents Energy consumption |
| **Warding Lamp** | Darkness protection and emergency defense |
| **Eroded Torch** | Rechargeable portable and placeable light |
| **Territory Anchor** | Defines a Player Territory Claim |
| **Territory Module** | Activates and manages Territory Claims |
| **Return Compass** | Tracks active death remains |
| **Death Chest** | Stores protected death inventory |
| **Eroded Block** | Decorative block and special crafting component |

See:

[[Special Items & Blocks]]

---

## Technical Information

| Property | Value |
|---|---|
| Mod ID | `eroded` |
| Current listed release | `1.1.1` |
| Minecraft | `1.21.6–1.21.11`, `26.1–26.3`, `26.4-snapshot-3` (experimental) |
| Mod loader | Fabric |
| Fabric Loader | Version-dependent |
| Fabric API | Version-dependent |
| Java for Minecraft 1.21.x | Java 21 |
| Java for Minecraft 26.x | Java 25 |
| Environment | Client + Server |
| Configuration | Native JSON under `config/ErodedWorld/` |
| Languages | English and Czech |
| Current release license | All Rights Reserved |

**Note:** Minimum dependency versions and build artifacts vary by Minecraft branch. See the matching version's release page and source branch. Historical releases may have different license notices; consult the relevant released files.


---

## Wiki Navigation

### Gameplay

- [[Getting Started]]
- [[Core Systems]]
- [[Energy & Stamina]]
- [[Mining & Collapse]]
- [[Darkness & Atmosphere]]
- [[Territory System]]
- [[Crafting & Quality]]
- [[Death System]]
- [[Special Items & Blocks]]

### Administration & Configuration

- [[Commands]]
- [[Configuration Guide]]
- [[Energy & Stamina Config]]
- [[Crafting & Quality Config]]
- [[Darkness & Atmosphere Config]]
- [[Territory & Ecosystem Config]]
- [[Death & Soul Recovery Config]]
- [[Combat & Movement Config]]
- [[Loot System Config]]

---

> **The world is not your enemy, but it is no longer your friend.**
