File:

```text
config/ErodedWorld/territory.json
```

---

## Threat weights

| Setting | Default | Meaning |
|---|---:|---|
| `server.enabled` | `true` | Enables or disables the Territory & Ecosystem system on the server. |
| `server.miningWeight` | `0.40` | Weight of mining activity when calculating local threat. Higher value makes mining increase threat more strongly. |
| `server.pollutionWeight` | `0.50` | Weight of pollution-like pressure when calculating local threat. Higher value makes pollution more dangerous. |
| `server.forestWeight` | `0.40` | Weight of forest or ecosystem condition in the threat calculation. Controls how strongly the local environment affects threat. |

---

## Cave collapse

| Setting | Default | Meaning |
|---|---:|---|
| `server.caveCollapseEnabled` | `true` | Enables or disables cave collapse events. |
| `server.miningThreshold` | `150` | Mining score required before cave collapse checks become dangerous. |
| `server.collapseCooldownMs` | `3000` | Minimum cooldown between collapse events, in milliseconds. |
| `server.stabilizerRadius` | `4` | Radius in blocks checked for stabilizer blocks that can prevent collapses. |
| `server.collapseMaxY` | `50` | Maximum Y-level where cave collapses can occur. Higher areas are safer from this system. |
| `server.collapseChanceLow` | `0.08` | Collapse chance used at lower danger levels. |
| `server.collapseChanceMid` | `0.18` | Collapse chance used at medium danger levels. |
| `server.collapseChanceHigh` | `0.35` | Collapse chance used at high danger levels. |
| `server.collapseMobSpawnChance` | `0.25` | Chance that a collapse event also spawns a hostile or Eroded-related mob threat. |

---

## Ecosystem

| Setting | Default | Meaning |
|---|---:|---|
| `server.ecosystemEnabled` | `true` | Enables or disables ecosystem degradation and regeneration. |
| `server.ecosystemIntervalTicks` | `100` | How often the ecosystem system runs, in ticks. `20` ticks = 1 second. |
| `server.grassDegradeChance` | `0.20` | Chance that grass or similar natural blocks degrade in high-threat areas. |
| `server.grassRegrowChance` | `0.4` | Chance that damaged natural blocks recover when the area becomes safer. |
| `server.permanentScarChance` | `0.05` | Chance that environmental damage becomes permanent or harder to regenerate. |
| `server.ecosystemVisibleRadiusBlocks` | `32` | Radius around players where ecosystem changes may be processed visibly. |
| `server.ecosystemAttemptsPerPlayer` | `6` | Number of ecosystem update attempts performed per player during each interval. |
| `server.ecosystemDegradeThreatThreshold` | `0.60` | Threat level required before ecosystem degradation can begin. |
| `server.ecosystemRegenThreatThreshold` | `0.30` | Threat level low enough for ecosystem regeneration to begin. |
| `server.ecosystemCalmDownDelay` | `1200` | Delay before an area can calm down and recover, in ticks. `1200` ticks = 60 seconds. |

---

## Mob spawning and buffs

| Setting | Default | Meaning |
|---|---:|---|
| `server.mobSpawnControlEnabled` | `true` | Enables or disables territory-based hostile mob spawning control. |
| `server.surfaceOnlySpawns` | `true` | If enabled, territory-controlled spawns are limited to surface-valid positions. |
| `server.mobMaxHp` | `40.0` | Maximum health value allowed for buffed territory mobs. |
| `server.mobMaxPerChunk` | `3` | Maximum number of special territory mobs allowed per chunk. |
| `server.spawnCheckInterval` | `600` | How often the territory spawn system checks for possible spawns, in ticks. `600` ticks = 30 seconds. |
| `server.spawnMinDistance` | `16.0` | Minimum distance from the player where special mobs may spawn. |
| `server.spawnMaxDistance` | `32.0` | Maximum distance from the player where special mobs may spawn. |
| `server.spawnAttempts` | `20` | Number of spawn position attempts per spawn check. |
| `server.mobBuffEnabled` | `true` | Enables or disables threat-based mob buffs. |
| `server.mobBuffThreshold` | `0.50` | Minimum threat level required before mobs can receive territory buffs. |
| `server.titleLow` | `Forsaken` | Name prefix or title used for lower-tier mutated mobs. |
| `server.titleMid` | `Eroded` | Name prefix or title used for medium-tier mutated mobs. |
| `server.titleHigh` | `Apocalypse` | Name prefix or title used for high-tier mutated mobs. |

---

## Spawn protection

| Setting | Default | Meaning |
|---|---:|---|
| `server.spawnProtectionEnabled` | `true` | Enables or disables spawn protection rules. |
| `server.spawnProtectionRadius` | `64` | Radius in blocks around spawn where protection rules apply. |
| `server.preventExplosions` | `true` | Prevents explosions from damaging protected spawn areas. |
| `server.preventBlockBreak` | `true` | Prevents players from breaking blocks inside the protected spawn area. |
| `server.preventBlockPlace` | `true` | Prevents players from placing blocks inside the protected spawn area. |
| `server.preventPistonPush` | `true` | Prevents pistons from moving blocks inside or into the protected spawn area. |
| `server.bypassCreative` | `true` | Allows players in Creative mode to bypass spawn protection. |
| `server.bypassOP` | `true` | Allows server operators to bypass spawn protection. |

---
> [!NOTE]
> Territory settings control real server-side gameplay behavior.  
> They affect cave collapse risk, ecosystem damage, special mob spawning, mutated mob strength, and spawn protection.

---
> [!TIP]
> If the world becomes too dangerous too quickly, lower `server.miningWeight`, `server.pollutionWeight`, `server.collapseChanceHigh`, or increase `server.miningThreshold`.
