# territory.json

Configuration file:

```text
config/ErodedWorld/territory.json
```

This file controls several independent server-side systems:

- Environmental Territory and Threat
- Cave Collapse
- Ecosystem degradation and recovery
- Territory State Pruning
- Eroded mob spawning and progression
- Spawn Protection
- Player Territory Claims

For gameplay explanations, see:

- [[Territory System]]
- [[Mining & Collapse]]

---

# Global Territory Settings

| Setting | Default | Meaning |
|---|---:|---|
| `server.enabled` | `true` | Enables the main Environmental Territory systems, Cave Collapse, ecosystem processing, Eroded territory spawning and Spawn Protection. |
| `server.miningWeight` | `0.40` | Weight of normalized mining pressure in Threat calculation. |
| `server.pollutionWeight` | `0.50` | Weight of normalized pollution in Threat calculation. |
| `server.forestWeight` | `0.40` | Weight of normalized forestation subtracted from Threat. |

> [!NOTE]
> In the current implementation, Player Territory Claims use their own `playerClaimProtectionEnabled` switch and are not gated everywhere by `server.enabled`.
>
> If you specifically want to disable Player Claims, use:
>
> ```json
> "playerClaimProtectionEnabled": false
> ```

---

# Territory Threat

Environmental Threat is clamped to:

```text
0.0–1.0
```

The current calculation is approximately:

```text
Mining contribution
+ Pollution contribution
- Forestation contribution
+ Mining Score contribution
```

Mining, pollution and forestation are normalized against:

```text
100
```

before their configured weights are applied.

The current `miningScore` contribution is additionally normalized against:

```text
300
```

and contributes up to:

```text
0.25 Threat
```

This `0.25` Mining Score contribution is currently hard-coded and does not have its own config option.

---

## miningWeight

Default:

```json
"miningWeight": 0.40
```

Increasing this value makes normal mining pressure contribute more strongly to Territory Threat.

---

## pollutionWeight

Default:

```json
"pollutionWeight": 0.50
```

Increasing this value makes pollution-producing activity more dangerous.

---

## forestWeight

Default:

```json
"forestWeight": 0.40
```

Forestation is **subtracted** from Threat.

Increasing this value makes logs, saplings and other forestation activity more effective at reducing local Threat.

---

# Cave Collapse

Default configuration:

```json
"caveCollapseEnabled": true,
"miningThreshold": 250,
"collapseCooldownMs": 3000,
"stabilizerRadius": 8,
"collapseMaxY": 50,
"collapseChanceLow": 0.08,
"collapseChanceMid": 0.18,
"collapseChanceHigh": 0.35,
"collapseMobSpawnChance": 0.25
```

---

## Cave Collapse Settings

| Setting | Default | Meaning |
|---|---:|---|
| `server.caveCollapseEnabled` | `true` | Enables Cave Collapse checks. |
| `server.miningThreshold` | `250` | Minimum `miningScore` required before Cave Collapse can occur. |
| `server.collapseCooldownMs` | `3000` | Cooldown between processed collapse events in the same Territory Cell. |
| `server.stabilizerRadius` | `8` | Horizontal search radius for valid overhead stabilizers. |
| `server.collapseMaxY` | `50` | Maximum block Y at which breaking a block can trigger Cave Collapse. |
| `server.collapseChanceLow` | `0.08` | Collapse chance while `miningScore < 500`. |
| `server.collapseChanceMid` | `0.18` | Collapse chance while `500 <= miningScore < 1000`. |
| `server.collapseChanceHigh` | `0.35` | Collapse chance while `miningScore >= 1000`. |
| `server.collapseMobSpawnChance` | `0.25` | Chance that an unblocked physical collapse also spawns a hostile collapse mob. |

---

## Collapse Chance Tiers

Collapse chance is based on **`miningScore`**, not the resolved Territory Threat.

Current tiers:

| Mining Score | Config value used |
|---|---|
| Below `500` | `collapseChanceLow` |
| `500–999` | `collapseChanceMid` |
| `1000+` | `collapseChanceHigh` |

The boundaries:

```text
500
1000
```

are currently part of the code and are not separately configurable.

`miningThreshold` determines when collapse checks are allowed to begin.

Example:

```json
"miningThreshold": 600
```

means the first possible collapse already uses:

```text
collapseChanceMid
```

because the cell has already passed 500 Mining Score.

---

## Collapse Cooldown

Default:

```text
3000 ms = 3 seconds
```

The cooldown is applied after:

- a real physical collapse
- a collapse blocked by an overhead stabilizer
- a collapse blocked by a held Warding Lamp

Continuous mining does not reset this cooldown unless an actual collapse event was processed.

---

## Stabilizer Radius

Default:

```text
8 blocks
```

The configured radius is horizontal only.

A valid stabilizer must also be located approximately:

```text
2–4 blocks above the player's feet
```

The search area is circular horizontally.

> [!IMPORTANT]
> Configuration validation currently accepts `stabilizerRadius` values up to `32`, but the active Cave Collapse handler caps the effective radius at:
>
> ```text
> 8
> ```
>
> Values above `8` currently provide no additional protection.

See:

[[Mining & Collapse]]

---

# Ecosystem

Default:

```json
"ecosystemEnabled": true,
"ecosystemIntervalTicks": 100,
"ecosystemVisibleRadiusBlocks": 32,
"ecosystemMaxPlayersPerSlice": 10,
"ecosystemAttemptsPerPlayer": 6,
"ecosystemSurfaceAttempts": 4,
"ecosystemLeafAttempts": 2,
"ecosystemLeafMinY": 60,
"ecosystemLeafMaxY": 140,
"ecosystemCalmDownDelay": 1200,
"ecosystemDegradeThreatThreshold": 0.60,
"ecosystemRegenThreatThreshold": 0.30,
"grassDegradeChance": 0.20,
"grassRegrowChance": 0.40,
"permanentScarChance": 0.05,
"ecosystemLeafLossMultiplier": 0.10,
"ecosystemLeafLossMaxChance": 0.30,
"ecosystemLeafLossMinChance": 0.02
```

---

## Ecosystem Settings

| Setting | Default | Meaning |
|---|---:|---|
| `server.ecosystemEnabled` | `true` | Enables visible environmental degradation and recovery. |
| `server.ecosystemIntervalTicks` | `100` | Number of server ticks between ecosystem processing cycles. |
| `server.ecosystemVisibleRadiusBlocks` | `32` | Horizontal radius around processed players used for visible ecosystem changes. |
| `server.ecosystemMaxPlayersPerSlice` | `10` | Maximum number of players processed in one ecosystem cycle. |
| `server.ecosystemAttemptsPerPlayer` | `6` | Legacy/fallback attempt count used when both specific surface and leaf attempt counts are zero. |
| `server.ecosystemSurfaceAttempts` | `4` | Surface degradation/regrowth attempts for each processed player. |
| `server.ecosystemLeafAttempts` | `2` | Leaf-loss attempts for each processed player during degradation. |
| `server.ecosystemLeafMinY` | `60` | Minimum Y used when searching for leaves to remove. |
| `server.ecosystemLeafMaxY` | `140` | Maximum Y used when searching for leaves to remove. |
| `server.ecosystemCalmDownDelay` | `1200` | Time since last mining activity required before regeneration can begin. |
| `server.ecosystemDegradeThreatThreshold` | `0.60` | Minimum Threat for degradation while mining activity is still recent. |
| `server.ecosystemRegenThreatThreshold` | `0.30` | Maximum Threat at which recovery can occur after the area has calmed down. |
| `server.grassDegradeChance` | `0.20` | Acceptance chance for each surface degradation attempt. |
| `server.grassRegrowChance` | `0.40` | Acceptance chance for each surface regrowth attempt. |
| `server.permanentScarChance` | `0.05` | Current base value used in the leaf-loss probability calculation. |
| `server.ecosystemLeafLossMultiplier` | `0.10` | Multiplier applied to `permanentScarChance` for leaf-loss attempts. |
| `server.ecosystemLeafLossMaxChance` | `0.30` | Maximum clamped leaf-loss chance. |
| `server.ecosystemLeafLossMinChance` | `0.02` | Minimum clamped leaf-loss chance. |

---

## Ecosystem Interval

Default:

```text
100 ticks
```

At the normal Minecraft tick rate:

```text
100 ticks = 5 seconds
```

Every cycle processes a limited number of players to avoid performing all ecosystem work at once.

---

## Visible Radius

Default:

```text
32 blocks
```

The active code currently enforces a minimum effective radius of:

```text
8 blocks
```

So values below 8 are accepted by config validation but behave as 8 during ecosystem processing.

---

## Attempts Per Player

The current default specific attempts are:

```text
Surface attempts: 4
Leaf attempts: 2
```

With these values active, `ecosystemAttemptsPerPlayer = 6` does not directly control the total number of attempts.

It currently acts as a fallback only when:

```text
ecosystemSurfaceAttempts = 0
ecosystemLeafAttempts = 0
```

In that situation, its value is used as the surface-attempt count.

---

# Ecosystem Degradation

Degradation requires both:

1. recent mining activity
2. Threat at or above `ecosystemDegradeThreatThreshold`

Default:

```text
Threat >= 0.60
```

while the cell is still considered recently mined.

Possible surface transformations include:

```text
Grass Block → Dirt
Dirt → Coarse Dirt
Coarse Dirt → Podzol
Moss Block → Dirt
Podzol → Dirt
```

Some vegetation above the selected surface block can also be destroyed.

---

# Ecosystem Recovery

Recovery requires:

- no recent mining activity
- Threat at or below the regeneration threshold
- remaining pollution or accumulated Mining Score state

Default calm-down delay:

```text
1200 ticks = 60 seconds
```

Default recovery threshold:

```text
Threat <= 0.30
```

During a recovery cycle, the current implementation can:

```text
Forestation +1
Pollution -1
Mining pressure -1
```

and can attempt to convert:

```text
Dirt / Coarse Dirt → Grass Block
```

when local brightness is sufficient.

> [!NOTE]
> Recovery reduces the decaying mining counter.
>
> It does **not** directly subtract from persistent `miningScore`.

---

# Leaf Loss

Leaf degradation uses a separate chance calculation.

The current base formula is approximately:

```text
permanentScarChance × ecosystemLeafLossMultiplier
```

and then the result is clamped between:

```text
ecosystemLeafLossMinChance
ecosystemLeafLossMaxChance
```

With the defaults:

```text
0.05 × 0.10 = 0.005
```

which is below the configured minimum, so the actual attempt acceptance chance becomes:

```text
0.02 = 2%
```

When that roll succeeds, the system makes several attempts to find a leaf block within the configured Y range.

> [!NOTE]
> Despite the historical name `permanentScarChance`, the current implementation uses this setting as part of the leaf-loss probability calculation.

---

# Territory State Pruning

State pruning removes old inactive Environmental Territory Cells from persistent saved data.

Default configuration:

```json
"statePruningEnabled": true,
"statePruneIntervalTicks": 6000,
"stateRetentionTicks": 432000
```

| Setting | Default | Meaning |
|---|---:|---|
| `server.statePruningEnabled` | `true` | Enables cleanup of inactive Environmental Territory Cells. |
| `server.statePruneIntervalTicks` | `6000` | How often the saved Territory state is checked for inactive cells. |
| `server.stateRetentionTicks` | `432000` | How long a cell can remain without real player-driven Territory activity before it is eligible for removal. |

---

## Default Pruning Times

```text
6000 ticks = 5 minutes
```

The pruning system checks approximately every 5 minutes of world game time.

Default retention:

```text
432000 ticks = 6 hours
```

of persistent server world time.

---

## What Counts as Activity?

Real player-driven Territory activity updates the cell's retention timestamp.

Examples include tracked:

- mining
- pollution-producing placement
- forestation-producing placement

Passive ecosystem processing does not replace this player-activity timestamp.

---

## What Is Removed?

When an inactive Territory Cell is pruned, the entire stored environmental cell is forgotten.

This includes values such as:

- mining
- pollution
- forestation
- `miningScore`
- last mining activity
- last collapse time

This is important because `miningScore` does not gradually decay by itself.

It can nevertheless disappear if the whole inactive cell is eventually pruned.

---

# Eroded Mob Spawning

Default:

```json
"mobSpawnControlEnabled": true,
"surfaceOnlySpawns": true,
"undergroundTolerance": 5,
"spawnCheckInterval": 1200,
"spawnAttempts": 20,
"spawnMinDistance": 14.0,
"spawnMaxDistance": 40.0,
"spawnKeepMinChance": 0.08,
"mobMaxPerChunk": 3,
"maxMobsPerSpawnCycle": 1,
"mobDespawnRadius": 64,
"mobMaxHp": 40.0,
"MobNameVisible": false,
"mobBuffEnabled": true,
"mobBuffThreshold": 0.40
```

---

## Mob Spawn Settings

| Setting | Default | Meaning |
|---|---:|---|
| `server.mobSpawnControlEnabled` | `true` | Enables Territory-driven special Eroded mob spawning. |
| `server.surfaceOnlySpawns` | `true` | Restricts Territory spawns to valid surface positions. |
| `server.undergroundTolerance` | `5` | Tolerance used by the surface-position test. |
| `server.spawnCheckInterval` | `1200` | Number of ticks between Territory spawn checks. |
| `server.spawnAttempts` | `20` | Maximum number of candidate-position attempts when searching for a spawn location. |
| `server.spawnMinDistance` | `14.0` | Minimum distance from the player for a Territory spawn. |
| `server.spawnMaxDistance` | `40.0` | Maximum horizontal search distance around the player. |
| `server.spawnKeepMinChance` | `0.08` | Minimum final spawn-cycle acceptance chance after Mining Score requirements are met. |
| `server.mobMaxPerChunk` | `3` | Maximum tagged Eroded mobs allowed in the selected spawn chunk. |
| `server.maxMobsPerSpawnCycle` | `1` | Maximum number of mobs attempted after a successful spawn-cycle roll. `0` disables spawning. |
| `server.mobDespawnRadius` | `64` | Distance from active players within which Territory-spawned Eroded mobs are kept alive. |
| `server.mobMaxHp` | `40.0` | Maximum health cap used by Territory-spawned Eroded mob scaling. |
| `server.MobNameVisible` | `false` | Controls permanent visibility of the custom Eroded mob name. |
| `server.mobBuffEnabled` | `true` | Enables application of the mutated/buffed tag at sufficient Threat. |
| `server.mobBuffThreshold` | `0.40` | Threat threshold above which spawned Eroded mobs become mutated/buffed. |

---

# Spawn Eligibility

Territory mob spawning requires the player's current Environmental Territory Cell to exist and have at least:

```text
miningScore >= miningThreshold
```

With defaults:

```text
miningScore >= 250
```

The spawn system then calculates Territory Threat.

Current spawn-cycle chance is approximately:

```text
max(spawnKeepMinChance, Threat × 0.4)
```

With default `spawnKeepMinChance = 0.08`, a qualifying Territory Cell therefore retains at least an:

```text
8%
```

spawn-cycle acceptance chance.

---

## Spawn Interval

Default:

```text
1200 ticks = 60 seconds
```

A spawn check is performed for each player in the world at this interval.

---

## Surface-Only Spawns

Default:

```json
"surfaceOnlySpawns": true
```

When enabled, the spawn search uses surface height information and avoids positions that appear too far below the world surface according to `undergroundTolerance`.

When disabled, the system searches around the player's current Y level instead.

This allows Eroded mobs to spawn in caves near actively mining players.

---

## maxMobsPerSpawnCycle

Default:

```text
1
```

A successful spawn cycle always attempts at least one mob when this setting is above zero.

Examples:

| Value | Possible count |
|---:|---|
| `0` | No Territory mobs spawned |
| `1` | Exactly 1 |
| `2` | 1–2 |
| `3` | 1–3 |

The actual result can still be lower if no valid position is found or the chunk already contains too many Eroded mobs.

---

## mobDespawnRadius

Territory-spawned Eroded mobs have an explicit lifecycle.

If at least one alive, non-spectator player is within:

```text
mobDespawnRadius
```

the mob is kept active.

If no qualifying player remains inside that radius, the Territory-spawned mob is discarded.

The configured radius must be at least as large as `spawnMaxDistance` so a newly spawned mob does not immediately despawn.

---

# Mob Titles & Progression

Default:

```json
"titleLow": "Forsaken",
"titleMid": "Eroded",
"titleHigh": "Apocalypse",
"titleMidThreshold": 250,
"titleHighThreshold": 1000
```

Current title boundaries are:

| Mining Score | Default title |
|---|---|
| `0–250` | Forsaken |
| `251–1000` | Eroded |
| `1001+` | Apocalypse |

> [!NOTE]
> `titleMidThreshold` is the upper boundary of the low tier in the current implementation.
>
> With the default `250`, the mid-tier title starts at `251`, not `250`.

Mob health also scales from Mining Score and Territory Threat, but is capped by:

```text
mobMaxHp
```

---

# Mob Buffing

Default:

```json
"mobBuffEnabled": true,
"mobBuffThreshold": 0.40
```

When enabled and the current Territory Threat is **greater than** the threshold, newly spawned special Eroded mobs receive the mutated tag used by additional Eroded behavior systems.

---

# Mob Sunlight Behavior

Default:

```json
"erodedMobSunProofChance": 0.35,
"erodedMobTempProtectionMinTicks": 600,
"erodedMobTempProtectionRandomTicks": 1200,
"erodedSkeletonBurnSeconds": 8.0
```

| Setting | Default | Meaning |
|---|---:|---|
| `server.erodedMobSunProofChance` | `0.35` | Chance that an Eroded special zombie/skeleton receives permanent sunlight protection. |
| `server.erodedMobTempProtectionMinTicks` | `600` | Minimum temporary sunlight-protection duration when permanent protection is not granted. |
| `server.erodedMobTempProtectionRandomTicks` | `1200` | Random extra temporary protection duration. |
| `server.erodedSkeletonBurnSeconds` | `8.0` | Configured burn duration used for Eroded skeleton daylight burning. |

Default minimum temporary protection:

```text
600 ticks = 30 seconds
```

Default random extra range is approximately:

```text
0–1199 ticks
```

or just under:

```text
60 seconds
```

---

# Spawn Protection

Default:

```json
"spawnProtectionEnabled": true,
"spawnProtectionRadius": 64,
"bypassCreative": true,
"bypassOP": true,
"preventExplosions": true,
"preventBlockBreak": true,
"preventBlockPlace": true,
"preventContainerUse": false,
"preventRedstoneControls": false,
"preventPressurePlates": false,
"preventProtectedEntityInteraction": true,
"preventPistonPush": true,
"preventFluidFlow": true,
"preventInventoryAutomationTransfer": true,
"preventDispenserDropperBoundaryActions": true,
"spawnPreventProjectileBoundaryActions": true,
"spawnPreventMobGriefing": true,
"spawnPreventVehicles": true,
"spawnPreventSpecialBlockUse": false
```

---

## Spawn Protection Settings

| Setting | Default | Meaning |
|---|---:|---|
| `server.spawnProtectionEnabled` | `true` | Enables Eroded World protection around the shared Overworld spawn. |
| `server.spawnProtectionRadius` | `64` | Main protection radius/extent around shared spawn. |
| `server.bypassCreative` | `true` | Allows Creative players to bypass configured player-action restrictions. |
| `server.bypassOP` | `true` | Allows permission-level 2 operators to bypass configured player-action restrictions. |
| `server.preventExplosions` | `true` | Protects the spawn area from explosion block damage. |
| `server.preventBlockBreak` | `true` | Blocks unauthorized block breaking. |
| `server.preventBlockPlace` | `true` | Blocks unauthorized block placement. |
| `server.preventContainerUse` | `false` | Blocks unauthorized container access when enabled. |
| `server.preventRedstoneControls` | `false` | Blocks configured redstone-control use when enabled. |
| `server.preventPressurePlates` | `false` | Blocks pressure-plate activation when enabled. |
| `server.preventProtectedEntityInteraction` | `true` | Protects configured entity interactions in spawn. |
| `server.preventPistonPush` | `true` | Prevents protected piston movement across the spawn boundary. |
| `server.preventFluidFlow` | `true` | Prevents protected fluid flow across the spawn boundary. |
| `server.preventInventoryAutomationTransfer` | `true` | Prevents protected automated inventory transfer across the spawn boundary. |
| `server.preventDispenserDropperBoundaryActions` | `true` | Prevents protected dispenser/dropper boundary actions. |
| `server.spawnPreventProjectileBoundaryActions` | `true` | Prevents protected projectile boundary actions. |
| `server.spawnPreventMobGriefing` | `true` | Prevents protected mob-griefing actions. |
| `server.spawnPreventVehicles` | `true` | Protects configured vehicle actions. |
| `server.spawnPreventSpecialBlockUse` | `false` | Blocks configured special-block use when enabled. |

---

# Spawn Safety

Spawn Protection also controls more than building permissions.

When active around the shared Overworld spawn, Eroded World can:

- prevent hostile Eroded Territory spawns for players inside the protected area
- push hostile mobs out of the protected spawn region
- clear hostile targets aimed at players inside spawn
- prevent normal Survival players inside spawn from taking damage

These safety behaviors are controlled by the main:

```text
server.enabled
server.spawnProtectionEnabled
server.spawnProtectionRadius
```

settings rather than by the individual block-action toggles.

---

# Creative and OP Bypass

Default:

```json
"bypassCreative": true,
"bypassOP": true
```

This means a player with operator permission level 2 can normally bypass Spawn Protection building restrictions even while remaining in Survival mode.

This is different from Player Territory Claims.

---

# Player Territory Claims

Default:

```json
"playerClaimProtectionEnabled": true,
"playerClaimRadius": 10,
"playerClaimActivationDelaySeconds": 60,
"maxClaimsPerPlayer": 4,
"preventPlayerClaimOverlap": true,
"claimCreativeBypass": true,
"protectClaimBlockBreak": true,
"protectClaimBlockPlace": true,
"protectClaimContainers": true,
"protectClaimFire": true,
"protectClaimExplosions": true,
"preventProjectileBoundaryActions": true,
"protectClaimMobGriefing": true,
"protectClaimVehicles": true,
"protectClaimFluidFlow": true,
"protectClaimInventoryAutomationTransfer": true,
"protectClaimDispenserDropperBoundaryActions": true
```

---

## Player Claim Settings

| Setting | Default | Meaning |
|---|---:|---|
| `server.playerClaimProtectionEnabled` | `true` | Enables Player Territory Claim creation and protection. |
| `server.playerClaimRadius` | `10` | Horizontal radius stored for newly created claims. |
| `server.playerClaimActivationDelaySeconds` | `60` | Stabilization delay before a pending claim becomes active. |
| `server.maxClaimsPerPlayer` | `4` | Maximum stored claims per owner. Values `<= 0` currently act as unlimited. |
| `server.preventPlayerClaimOverlap` | `true` | Rejects new claims whose horizontal areas overlap existing claims. |
| `server.claimCreativeBypass` | `true` | Allows Creative-mode players to bypass claim restrictions and claim-count limits. |
| `server.protectClaimBlockBreak` | `true` | Enforces owner/trusted `BREAK` permission. |
| `server.protectClaimBlockPlace` | `true` | Enforces owner/trusted `BUILD` permission. |
| `server.protectClaimContainers` | `true` | Enforces owner/trusted `CONTAINERS` permission. |
| `server.protectClaimFire` | `true` | Enforces owner/trusted `FIRE` permission for supported fire/fluid player actions. |
| `server.protectClaimExplosions` | `true` | Prevents explosion block damage inside active claims. |
| `server.preventProjectileBoundaryActions` | `true` | Prevents protected projectile actions across claim boundaries. |
| `server.protectClaimMobGriefing` | `true` | Prevents protected mob-griefing behavior in claims. |
| `server.protectClaimVehicles` | `true` | Protects vehicle interactions according to claim permissions. |
| `server.protectClaimFluidFlow` | `true` | Prevents protected fluid flow across claim boundaries. |
| `server.protectClaimInventoryAutomationTransfer` | `true` | Prevents protected automated inventory transfer across claim boundaries. |
| `server.protectClaimDispenserDropperBoundaryActions` | `true` | Prevents protected dispenser/dropper actions across claim boundaries. |

---

# Effective Claim Radius

Default:

```text
Radius 10
```

produces:

```text
21 × 21 blocks
```

of horizontal claim area.

The implementation clamps the effective radius to at least:

```text
1
```

even though config validation accepts `0`.

So:

```json
"playerClaimRadius": 0
```

currently behaves as an effective radius of:

```text
1
```

---

# Activation Delay

Default:

```text
60 seconds
```

The implementation also clamps the effective activation delay to at least:

```text
1 second
```

Therefore:

```json
"playerClaimActivationDelaySeconds": 0
```

does not currently create a truly instant claim.

---

# Claim Limit

Default:

```text
4 claims per player
```

Current special behavior:

```text
maxClaimsPerPlayer <= 0
```

acts as:

```text
unlimited claims
```

Creative bypass also ignores the normal claim-count limit when enabled.

---

# Claim Bypass

Player Claims use:

```json
"claimCreativeBypass": true
```

for bypass.

This checks **Creative mode**.

There is currently no separate OP-bypass option for Player Claims.

An operator remaining in Survival mode does not automatically receive the normal claim bypass simply because they are OP.

---

# Claim Permissions

Trusted players can be granted the following per-claim permissions:

```text
BUILD
BREAK
CONTAINERS
REDSTONE
FIRE
ENTITIES
```

The global config has dedicated toggles for several protection categories.

However, `REDSTONE` and `ENTITIES` permission checks are currently part of the active Player Claim system whenever claim protection is enabled; there are no separate global `protectClaimRedstone` or `protectClaimEntities` booleans in `territory.json`.

The Territory Anchor itself is more strongly protected:

```text
Only the owner can break the Anchor in normal Survival gameplay.
```

A trusted player's `BREAK` permission does not allow removal of the Anchor.

See:

[[Territory System]]

---

# Validation

The configuration system validates Territory values before activating them.

Examples include:

- probabilities must remain between `0.0` and `1.0`
- `stabilizerRadius` must remain between `0` and `32`
- ecosystem interval must be at least `1`
- ecosystem leaf maximum Y must be at least leaf minimum Y
- pruning interval must be at least `20` ticks
- retention must be at least `1200` ticks
- spawn distances must be finite and logically ordered
- `mobDespawnRadius` must be at least `spawnMaxDistance`
- `mobMaxHp` must be positive and finite
- `titleHighThreshold` must be at least `titleMidThreshold`
- Spawn Protection and Player Claim radii must remain between `0` and `256`
- `maxClaimsPerPlayer` must remain between `0` and `64`

Invalid values are rejected by the native Eroded World configuration system.

See:

[[Configuration Guide]]

---

# Recommended Tuning

## Make Territory Threat grow more slowly

Decrease:

```json
"miningWeight": 0.30,
"pollutionWeight": 0.35
```

or increase the effect of forestation:

```json
"forestWeight": 0.50
```

---

## Make Cave Collapse less frequent

Increase:

```json
"miningThreshold": 400
```

and/or reduce:

```json
"collapseChanceLow": 0.05,
"collapseChanceMid": 0.12,
"collapseChanceHigh": 0.25
```

---

## Allow underground Eroded spawns

Set:

```json
"surfaceOnlySpawns": false
```

The spawn search then works around the player's current vertical level instead of using only the surface.

---

## Reduce Eroded mob population

Lower:

```json
"maxMobsPerSpawnCycle": 1
```

and/or:

```json
"mobMaxPerChunk": 2
```

You can completely disable new Territory mob spawning with:

```json
"maxMobsPerSpawnCycle": 0
```

or:

```json
"mobSpawnControlEnabled": false
```

---

## Keep Environmental Territory history longer

Increase:

```json
"stateRetentionTicks": 864000
```

This corresponds to approximately:

```text
12 hours of server world time
```

---

## Disable State Pruning

Set:

```json
"statePruningEnabled": false
```

Environmental Territory Cells will no longer be automatically removed for inactivity.

This can preserve long-term Territory history but may increase saved-state size on servers that explore many different regions.

---

## Allow unlimited Player Claims

Set:

```json
"maxClaimsPerPlayer": 0
```

In the current implementation, zero disables the normal per-player claim limit.

---

# Related Pages

- [[Territory System]]
- [[Mining & Collapse]]
- [[Special Items & Blocks]]
- [[Commands]]
- [[Configuration Guide]]
