# Eroded World Wiki

Welcome to the official documentation for **Eroded World**.

**Eroded World** is a hardcore survival overhaul for Minecraft Fabric where the world reacts to player activity.

> Darkness is not cosmetic.  
> Mining has consequences.  
> Energy defines your limits.

---

## Supported Minecraft Versions

Eroded World is maintained for multiple Minecraft versions.

Current supported version range:

```text
Minecraft 1.21.6 – 26.2
```

Current maintained branches include:

- Minecraft 1.21.6 – 1.21.8
- Minecraft 1.21.9
- Minecraft 1.21.10
- Minecraft 1.21.11
- Minecraft 26.1 – 26.1.2
- Minecraft 26.2

> [!NOTE]
> A Minecraft 26.3 branch also exists, but it should be listed here as fully supported only after that build is confirmed for release.

General requirements:

- Fabric Loader
- Fabric API
- Java 21+

Exact Fabric Loader and Fabric API minimum versions can differ between Minecraft branches.

> [!IMPORTANT]
> **Cloth Config API is not required.**
>
> Eroded World uses its own native JSON configuration system.

Eroded World is a **client + server mod**.  
For multiplayer, install the matching Eroded World version on both the server and connecting clients.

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

Crafting can consume Energy and improve two Crafting Growth skills:

- Woodworking
- Smelting

Supported equipment can receive:

- **Poor**
- **Standard**
- **Excellent**

Quality affects durability and interacts with repairs and input-item Quality.

- [[Crafting & Quality]]
- [[Crafting & Quality Config]]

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
| Minecraft | `1.21.6 – 26.2` |
| Loader | Fabric |
| Fabric Loader | Version-dependent |
| Fabric API | Version-dependent |
| Java | `21+` |
| Environment | Client + Server |
| Configuration | Native JSON configuration |
| Languages | English and Czech |

> [!NOTE]
> The exact Eroded World build number and dependency minimums depend on the selected Minecraft version.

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
