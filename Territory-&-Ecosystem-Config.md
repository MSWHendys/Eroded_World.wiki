# territory.json

File:

```text
config/ErodedWorld/territory.json
```

---

## Server: global and threat

| Setting | Default | Meaning |
|---|---:|---|
| `server.enabled` | `true` | Enables or disables the entire Territory system. |
| `server.miningWeight` | `0.40` | Weight of mining activity when calculating territory threat. |
| `server.pollutionWeight` | `0.50` | Weight of pollution when calculating territory threat. |
| `server.forestWeight` | `0.40` | Weight of forest damage or forest state when calculating territory threat. |

---

## Server: cave collapse

| Setting | Default | Meaning |
|---|---:|---|
| `server.caveCollapseEnabled` | `true` | Enables or disables cave collapse events. |
| `server.miningThreshold` | `250` | Mining score required before dangerous territory effects can begin. |
| `server.collapseCooldownMs` | `3000` | Cooldown between cave collapse events in milliseconds. |
| `server.stabilizerRadius` | `8` | Radius in blocks where stabilizers can protect against cave collapse. |
| `server.collapseMaxY` | `50` | Maximum Y level where cave collapses can occur. |
| `server.collapseChanceLow` | `0.08` | Collapse chance at low threat levels. |
| `server.collapseChanceMid` | `0.18` | Collapse chance at medium threat levels. |
| `server.collapseChanceHigh` | `0.35` | Collapse chance at high threat levels. |
| `server.collapseMobSpawnChance` | `0.25` | Chance that a cave collapse also spawns a hostile mob. |

---

## Server: ecosystem

| Setting | Default | Meaning |
|---|---:|---|
| `server.ecosystemEnabled` | `true` | Enables or disables ecosystem degradation and recovery. |
| `server.ecosystemIntervalTicks` | `100` | How often the ecosystem system updates. 20 ticks = 1 second. |
| `server.ecosystemVisibleRadiusBlocks` | `32` | Radius around players where visible ecosystem changes can occur. |
| `server.ecosystemMaxPlayersPerSlice` | `10` | Maximum number of players processed during one ecosystem update slice. |
| `server.ecosystemAttemptsPerPlayer` | `6` | Number of ecosystem change attempts per processed player. |
| `server.ecosystemSurfaceAttempts` | `4` | Number of surface block change attempts per update. |
| `server.ecosystemLeafAttempts` | `2` | Number of leaf change attempts per update. |
| `server.ecosystemLeafMinY` | `60` | Minimum Y level where leaf changes can occur. |
| `server.ecosystemLeafMaxY` | `140` | Maximum Y level where leaf changes can occur. |
| `server.ecosystemCalmDownDelay` | `1200` | Delay after recent disturbance before the ecosystem can recover. |
| `server.ecosystemDegradeThreatThreshold` | `0.60` | Threat level required before ecosystem degradation begins. |
| `server.ecosystemRegenThreatThreshold` | `0.30` | Threat level below which ecosystem recovery can begin. |
| `server.grassDegradeChance` | `0.20` | Chance that grass or similar surface blocks degrade. |
| `server.grassRegrowChance` | `0.40` | Chance that degraded surface blocks recover into grass. |
| `server.permanentScarChance` | `0.05` | Chance that terrain degradation leaves a more permanent scar. |
| `server.ecosystemLeafLossMultiplier` | `0.10` | Multiplier applied to leaf loss chance. |
| `server.ecosystemLeafLossMaxChance` | `0.30` | Maximum chance for leaf loss. |
| `server.ecosystemLeafLossMinChance` | `0.02` | Minimum chance for leaf loss. |

---

## Server: mob spawning

| Setting | Default | Meaning |
|---|---:|---|
| `server.mobSpawnControlEnabled` | `true` | Enables or disables special Eroded mob spawning based on territory state. |
| `server.surfaceOnlySpawns` | `true` | Restricts special mob spawning to surface positions. |
| `server.undergroundTolerance` | `5` | Tolerance used when checking whether a position counts as underground. |
| `server.spawnCheckInterval` | `1200` | How often the special mob spawn system checks for spawn attempts. 20 ticks = 1 second. |
| `server.spawnAttempts` | `20` | Number of attempts to find a valid spawn position. |
| `server.spawnMinDistance` | `14.0` | Minimum spawn distance from the player in blocks. |
| `server.spawnMaxDistance` | `40.0` | Maximum spawn distance from the player in blocks. |
| `server.spawnKeepMinChance` | `0.08` | Minimum spawn chance once the required conditions are met. |
| `server.mobMaxPerChunk` | `3` | Maximum number of special Eroded mobs allowed per chunk. |
| `server.maxMobsPerSpawnCycle` | `1` | Maximum number of special mobs spawned during one spawn cycle. |
| `server.mobDespawnRadius` | `64` | Radius used for special mob behavior and cleanup around players. |
| `server.mobMaxHp` | `40.0` | Maximum health special Eroded mobs can reach. |
| `server.MobNameVisible` | `false` | Controls whether special mob custom names are visible. |
| `server.mobBuffEnabled` | `true` | Enables or disables mob buffs based on territory threat. |
| `server.mobBuffThreshold` | `0.40` | Threat level required before special mobs receive stronger stats. |

---

## Server: mob titles and sunlight

| Setting | Default | Meaning |
|---|---:|---|
| `server.titleLow` | `Forsaken` | Title used for low-tier special Eroded mobs. |
| `server.titleMid` | `Eroded` | Title used for mid-tier special Eroded mobs. |
| `server.titleHigh` | `Apocalypse` | Title used for high-tier special Eroded mobs. |
| `server.titleMidThreshold` | `250` | Mining score required for the mid-tier mob title. |
| `server.titleHighThreshold` | `1000` | Mining score required for the high-tier mob title. |
| `server.erodedMobSunProofChance` | `0.35` | Chance that a special Eroded mob receives permanent sun protection. |
| `server.erodedMobTempProtectionMinTicks` | `600` | Minimum duration of temporary sun protection in ticks. |
| `server.erodedMobTempProtectionRandomTicks` | `1200` | Additional random duration added to temporary sun protection. |
| `server.erodedSkeletonBurnSeconds` | `8.0` | Burn duration applied to special skeletons exposed to direct daylight. |

---

## Server: spawn protection

| Setting | Default | Meaning |
|---|---:|---|
| `server.spawnProtectionEnabled` | `true` | Enables or disables protection around the world spawn area. |
| `server.spawnProtectionRadius` | `64` | Radius of the protected spawn area in blocks. |
| `server.bypassCreative` | `true` | Allows creative-mode players to bypass spawn protection. |
| `server.bypassOP` | `true` | Allows operators to bypass spawn protection. |
| `server.preventExplosions` | `true` | Prevents explosions inside the protected spawn area. |
| `server.preventBlockBreak` | `true` | Prevents block breaking inside the protected spawn area. |
| `server.preventBlockPlace` | `true` | Prevents block placing inside the protected spawn area. |
| `server.preventContainerUse` | `false` | Prevents container use inside the protected spawn area. |
| `server.preventRedstoneControls` | `false` | Prevents use of redstone controls inside the protected spawn area. |
| `server.preventPressurePlates` | `false` | Prevents pressure plate activation inside the protected spawn area. |
| `server.preventProtectedEntityInteraction` | `true` | Prevents interaction with protected entities inside the spawn area. |
| `server.preventPistonPush` | `true` | Prevents piston movement across spawn protection boundaries. |
| `server.preventFluidFlow` | `true` | Prevents fluid flow across spawn protection boundaries. |
| `server.preventInventoryAutomationTransfer` | `true` | Prevents automated inventory transfer across spawn protection boundaries. |
| `server.preventDispenserDropperBoundaryActions` | `true` | Prevents dispenser and dropper actions across spawn protection boundaries. |
| `server.spawnPreventProjectileBoundaryActions` | `true` | Prevents projectile actions across spawn protection boundaries. |
| `server.spawnPreventMobGriefing` | `true` | Prevents mob griefing inside the protected spawn area. |
| `server.spawnPreventVehicles` | `true` | Prevents vehicle interactions inside the protected spawn area. |
| `server.spawnPreventSpecialBlockUse` | `false` | Prevents special block use inside the protected spawn area. |

---

## Server: player claims

| Setting | Default | Meaning |
|---|---:|---|
| `server.playerClaimProtectionEnabled` | `true` | Enables or disables player claim protection. |
| `server.playerClaimRadius` | `10` | Radius of one player claim in blocks. |
| `server.playerClaimActivationDelaySeconds` | `60` | Delay before a newly created claim becomes active. |
| `server.maxClaimsPerPlayer` | `4` | Maximum number of claims one player can own. |
| `server.preventPlayerClaimOverlap` | `true` | Prevents player claims from overlapping. |
| `server.claimCreativeBypass` | `true` | Allows creative-mode players to bypass claim protection. |
| `server.protectClaimBlockBreak` | `true` | Prevents unauthorized players from breaking blocks in protected claims. |
| `server.protectClaimBlockPlace` | `true` | Prevents unauthorized players from placing blocks in protected claims. |
| `server.protectClaimContainers` | `true` | Prevents unauthorized players from using containers in protected claims. |
| `server.protectClaimFire` | `true` | Prevents unauthorized players from using fire in protected claims. |
| `server.protectClaimExplosions` | `true` | Prevents explosions from damaging protected claims. |
| `server.preventProjectileBoundaryActions` | `true` | Prevents projectile actions across claim boundaries. |
| `server.protectClaimMobGriefing` | `true` | Prevents mob griefing inside protected claims. |
| `server.protectClaimVehicles` | `true` | Prevents unauthorized vehicle interactions in protected claims. |
| `server.protectClaimFluidFlow` | `true` | Prevents fluid flow across claim boundaries. |
| `server.protectClaimInventoryAutomationTransfer` | `true` | Prevents automated inventory transfer across claim boundaries. |
| `server.protectClaimDispenserDropperBoundaryActions` | `true` | Prevents dispenser and dropper actions across claim boundaries. |

---
> [!NOTE]
> Territory settings control real server-side gameplay behavior.  
> They affect cave collapse risk, ecosystem damage, special mob spawning, mutated mob strength, and spawn protection.

---
> [!TIP]
> If the world becomes too dangerous too quickly, lower `server.miningWeight`, `server.pollutionWeight`, `server.collapseChanceHigh`, or increase `server.miningThreshold`.
