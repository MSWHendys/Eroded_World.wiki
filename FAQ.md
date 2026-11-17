This page answers common questions about **Eroded World**.

For detailed explanations, use the linked Wiki pages throughout this FAQ.

---

# General

## What is Eroded World?

**Eroded World** is a Fabric survival overhaul built around a world that reacts to player activity.

Its main systems include:

- Energy & Stamina
- mining fatigue and Cave Collapse
- dangerous Darkness
- Territory Threat and ecosystem degradation
- Player Territory Claims
- Crafting Growth and item Quality
- Eroded Loot
- Death Chest and Return Compass recovery

Start here:

[[Getting Started]]

[[Core Systems]]

---

## Is Eroded World only for singleplayer?

No.

Eroded World supports:

- singleplayer
- multiplayer servers

Important gameplay state is handled server-side, while visual/client systems are synchronized where necessary.

For multiplayer, use the matching Eroded World build on the server and clients.

---

## Which Minecraft versions are supported?

Eroded World 1.1.1 has separate Fabric builds for Minecraft **1.21.6–1.21.11**, **26.1–26.3**, and **26.4-snapshot-3** (experimental).

| Minecraft | Java | Status |
|---|---|---|
| 1.21.6–1.21.11 | 21 | Supported |
| 26.1–26.3 | 25 | Supported |
| 26.4-snapshot-3 | 25 | Experimental |

Choose the download that matches your Minecraft version: [Modrinth](https://modrinth.com/mod/eroded-world) or [CurseForge](https://www.curseforge.com/minecraft/mc-mods/eroded-world).

---

## What dependencies do I need?

Install **Fabric Loader** and **Fabric API** versions compatible with your selected Minecraft and Eroded World build. Eroded World includes client and server systems.

**Cloth Config API and Cardinal Components API are not direct requirements of current Eroded World builds.** An additional modpack may independently require these or other libraries.

For exact dependency minimums, consult the download page of the specific build rather than using a single value for all Minecraft versions.

---

## Do I need Cardinal Components?

No.

Cardinal Components is not a direct dependency of the current Eroded World build.

---

## Can I use Eroded World with other mods?

Usually yes.

Mods that add:

- food
- tools
- mobs
- structures
- biomes
- blocks

can often work normally.

However, mods that replace the same gameplay systems may require testing and balance adjustments.

Always test a modpack before using it on a production server.

---

# Energy & Stamina

## What is the maximum Energy?

Default:

```text
100 Energy
```

See:

[[Energy & Stamina]]

---

## What are the default Energy states?

Default thresholds:

```text
51–100% → Normal
21–50%  → Tired
1–20%   → Exhausted
0%      → Empty
```

These thresholds are configurable.

---

## Can I mine at 0 Energy?

**Yes, by default.**

The current default is:

```json
"allowMiningAtZero": true
```

At 0 Energy, mining continues at the configured critical speed.

Default:

```text
10% mining speed
```

So reaching zero does not completely block block-breaking.

---

## Then what does `blockWorkAtZero` do?

`energy.server.core.blockWorkAtZero` is used by Energy-aware work checks such as Crafting.

With the default:

```json
"blockWorkAtZero": true
```

a Crafting operation can be rejected when the player cannot afford its Energy cost.

Mining has its own setting:

```json
"allowMiningAtZero": true
```

and is handled separately.

---

## Why is mining slower when my Energy is low?

Default mining-speed bands are:

```text
51–100% Energy → 100% speed
21–50% Energy  → 50% speed
0–20% Energy   → 10% speed
```

This is independent of the Energy amount consumed by each block.

---

## Why does mining with the wrong tool consume so much Energy?

Eroded World distinguishes between:

- hard blocks
- soft blocks
- suitable tools
- slow tools
- wrong tools

Default hard-block values are especially punishing for an unsuitable tool:

```text
Hard block base: 1 Energy / 4 blocks
Wrong-tool multiplier: ×20
```

Using the correct Vanilla tool class is therefore important.

---

## Does mining every block increase Territory mining state?

Yes.

A successfully player-broken block increases the local Environmental Territory's mining activity and `miningScore`.

Certain blocks such as ores and substantial stone/base material can add additional mining pressure.

See:

[[Territory System]]

---

## How do I restore Energy?

Current recovery methods include:

- passive regeneration
- eating food
- sleeping
- Energy Drink

Default passive regeneration:

```text
+1 Energy every 15 seconds
```

Sleeping restores Energy to full by default.

---

## Does every food restore the same Energy?

No.

Food is categorized and modified according to preparation.

Default base categories include:

| Category | Base Energy |
|---|---:|
| Fruit | `2` |
| Vegetable | `2` |
| Grain | `3` |
| Meat | `4` |
| Fish | `3` |
| Meal | `6` |

Preparation multipliers include:

```text
Raw       ×0.6
Cooked    ×1.2
Processed ×1.5
Special   ×2.0
```

Food-poisoning-tagged food can instead remove Energy.

---

## What does sleeping do?

By default, waking from sleep restores the player's Energy to maximum.

Config:

```json
"sleepRestoresFull": true
```

---

## What does the Energy Drink do?

The Energy Drink restores Energy to maximum.

It requires Vanilla XP Level 10 to craft, but the XP levels are not consumed.

See:

[[Special Items & Blocks]]

---

## What does the Energy Stabilizer do?

The Energy Stabilizer is internally registered as:

```text
eroded:adrenaline_shot
```

It temporarily prevents normal Energy consumption.

Default duration:

```text
120 seconds
```

It also requires Vanilla XP Level 10 to craft without consuming the levels.

---

## What happens at 0 Energy?

Reaching zero triggers **Energy Collapse**.

Default behavior:

```text
Duration: 5 seconds
Movement speed: 50%
Sprint stopped
```

The player recovers from Collapse with:

```text
1 Energy
```

---

# Sprint & Dodge

## Does sprinting consume Energy?

Yes, by default.

Current default:

```text
1 Energy every 10 ticks
```

At normal 20 TPS:

```text
≈ 2 Energy per second
```

---

## Why did sprinting stop before I reached exactly 0 Energy?

Default:

```json
"minEnergyToSprint": 2
```

With:

```json
"stopSprintWhenEmpty": true
```

the custom sprint system stops sprinting when Energy falls below this threshold.

The setting name says "Empty", but the actual check uses `minEnergyToSprint`.

---

## How do I dodge?

Quickly double-tap a movement key:

```text
W W → forward
S S → backward
A A → left
D D → right
```

The second press must occur within approximately:

```text
250 ms
```

---

## What is the default dodge cost?

Default:

```text
15 Energy
```

Cooldown:

```text
60 ticks = 3 seconds
```

Maximum distance:

```text
2.8 blocks
```

---

## Why did my dodge fail?

Common reasons:

- not enough Energy
- dodge cooldown still active
- no collision-safe destination
- backward dodge disabled
- sideways dodge disabled
- dodge system disabled

The server searches for a safe horizontal destination rather than blindly teleporting the full distance.

---

# Mining & Cave Collapse

## Why did my tunnel collapse?

Cave Collapse is primarily driven by local:

```text
miningScore
```

and mining conditions.

Default requirements include:

```text
miningScore >= 250
Y <= 50
```

plus cooldown and chance checks.

Territory Threat is **not** the direct collapse-chance tier selector.

See:

[[Mining & Collapse]]

---

## What are the default collapse chances?

Current default tiers:

```text
miningScore 250–499  → 8%
miningScore 500–999  → 18%
miningScore 1000+    → 35%
```

The first tier begins only after `miningThreshold` is reached.

---

## How do I protect a tunnel from collapse?

Use valid stabilizer blocks overhead.

Current stabilizers use:

```text
#eroded:stabilizers
```

A support should be approximately:

```text
2–4 blocks above the player's feet
```

Default horizontal search radius:

```text
8 blocks
```

The held Warding Lamp can also block a Cave Collapse.

---

## Can I set `stabilizerRadius` above 8?

The config validator currently allows values up to:

```text
32
```

but the active Cave Collapse handler caps the effective radius at:

```text
8
```

So values above 8 currently provide no additional protection.

---

## Does `miningScore` decay over time?

Not gradually by itself.

Normal mining/pollution/forestation counters can decay or recover, but persistent `miningScore` is not directly reduced by ordinary ecosystem recovery.

However, the entire inactive Environmental Territory Cell can eventually be removed by **State Pruning**.

Default retention:

```text
432000 ticks
≈ 6 hours of server world time
```

Once the whole cell is pruned, its `miningScore` is forgotten with it.

---

## Why did a mob appear during a collapse?

A real unblocked collapse can also spawn a hostile mob.

Default chance:

```text
25%
```

Possible collapse mobs include Vanilla hostile types such as:

- Zombie
- Skeleton
- Spider
- Creeper

---

# Territory & Ecosystem

## What is an Environmental Territory Cell?

The world is divided into persistent environmental cells.

Each cell currently covers:

```text
3 × 3 chunks
```

or approximately:

```text
48 × 48 blocks
```

The cell tracks values such as:

- mining
- pollution
- forestation
- `miningScore`
- activity timing
- collapse timing

---

## What is Territory Threat?

Threat is a local value:

```text
0.0–1.0
```

It is calculated from environmental state such as:

- mining pressure
- pollution
- forestation
- Mining Score contribution

Higher Threat affects systems including:

- ecosystem degradation
- mutated mob behavior
- Light Eater activation
- Territory-driven mob behavior/spawning

---

## Does Threat directly control Cave Collapse chance?

No.

The current Cave Collapse chance tiers use:

```text
miningScore
```

not Threat.

Threat and `miningScore` are related through the broader Territory system, but they are not interchangeable.

---

## Does Threat directly make the player's screen darker?

No.

Player dangerous Darkness is primarily based on actual:

- Block Light
- Sky Light

Territory Threat becomes relevant to advanced hostile behavior such as Light Eaters.

---

## Can damaged ecosystem areas recover?

Yes.

Default recovery requires:

- the area to be calm long enough
- Threat at or below the regeneration threshold

Default:

```text
Calm-down delay: 1200 ticks = 60 seconds
Regeneration Threat: <= 0.30
```

Recovery can reduce ordinary mining/pollution pressure and regrow some terrain.

It does not directly subtract from `miningScore`.

---

## What are mutated mobs?

Territory-spawned Eroded mobs can receive an internal mutated tag when local Threat is high enough.

Default threshold:

```text
Threat > 0.40
```

Mutated mobs can interact with additional systems such as Light Eater behavior.

---

# Player Territory Claims

## Are Environmental Territory Cells the same thing as Player Claims?

No.

They are separate systems.

### Environmental Territory

Tracks world pressure and danger.

### Player Territory Claim

Protects a player's built area.

See:

[[Territory System]]

---

## How do I create a Player Claim?

Use:

- Territory Anchor
- Territory Module

Place the Anchor and activate the pending claim with a Territory Module.

Default activation delay:

```text
60 seconds
```

---

## How large is a default Player Claim?

Default radius:

```text
10 blocks
```

This creates approximately:

```text
21 × 21 blocks
```

horizontally.

The claim protects the vertical column through all Y levels.

---

## How many claims can I have?

Default:

```text
4 claims per player
```

Current special behavior:

```text
maxClaimsPerPlayer <= 0
```

means unlimited claims.

---

## Can claims overlap?

Not by default.

```json
"preventPlayerClaimOverlap": true
```

prevents new claim areas from overlapping existing claims.

---

## Can trusted players use my claim?

Yes.

Per-player claim permissions include:

```text
BUILD
BREAK
CONTAINERS
REDSTONE
FIRE
ENTITIES
```

---

## Can a trusted player break my Territory Anchor?

No, not in normal Survival gameplay.

The Anchor itself is owner-protected.

A trusted `BREAK` permission does not grant permission to remove the owner's Anchor.

---

## Can an OP bypass Player Claims in Survival?

Not automatically.

Current Player Claim bypass is based on:

```json
"claimCreativeBypass": true
```

So Creative mode can bypass claims when enabled.

Simply being OP while remaining in Survival does not provide the normal Player Claim bypass.

This is different from Spawn Protection.

---

## Can OP bypass Spawn Protection?

By default, yes.

Spawn Protection defaults include:

```json
"bypassOP": true,
"bypassCreative": true
```

---

# Darkness

## Why is the screen so dark even with Minecraft brightness at maximum?

Eroded World has its own visual Darkness system.

The server considers the player to be in dangerous darkness when:

```text
max(Block Light, Sky Light) < 3
```

The client then smoothly applies Eroded World's Darkness effect.

Minecraft brightness alone is not intended to remove this mechanic.

See:

[[Darkness & Atmosphere]]

---

## Why do I hear a heartbeat?

Heartbeat warns that the client Darkness state has become dangerous enough to latch.

Its speed changes with local darkness.

Default interval range:

```text
40–120 ticks
≈ 2–6 seconds
```

---

## Can I change the heartbeat?

Yes.

Use:

```mcfunction
/eroded sound volume <1-10>
```

```mcfunction
/eroded sound delay <1-10>
```

```mcfunction
/eroded sound info
```

```mcfunction
/eroded sound reset
```

These commands are player-accessible.

---

## Why are mobs running away from light?

Normal hostile mobs can use the Eroded light-fear system.

Default fear threshold:

```text
Block Light >= 4
```

This behavior does not require high Territory Threat.

---

## Why is a mob destroying torches?

That is the **Light Eater** system.

Current requirements include:

- hostile mob
- mutated Eroded tag
- enough Territory Threat
- nearby supported light source

Default Light Eater Threat requirement:

```text
0.60
```

---

## Which lights can Light Eaters destroy?

The currently audited build recognizes:

- Torch
- Wall Torch
- Soul Torch
- Soul Wall Torch
- Lantern
- Soul Lantern
- Campfire
- Soul Campfire

---

## Why is the Light Eater not destroying the Eroded Torch?

In the currently audited build, the Light Eater target list does not include:

```text
eroded:eroded_torch
eroded:eroded_wall_torch
```

So this is currently an implementation limitation rather than a config problem.

---

## What does the Warding Lamp do?

While held, the Warding Lamp can:

- provide dynamic light
- suppress visual Darkness
- interfere with hostile targeting
- suppress nearby Light Eaters
- block Cave Collapse

When placed, it acts as a one-use emergency monster-clearing device in approximately an 8-block radius and destroys itself.

See:

[[Special Items & Blocks]]

---

## How long does the Warding Lamp last?

Default:

```text
120 seconds
```

of active held-light use.

---

## How does the Eroded Torch recharge?

Default maximum held-light charge:

```text
~120 seconds
```

Default recharge:

```text
~1 second of charge per second
```

Inventory torches recharge automatically.

A held torch can also recharge while inactive when enabled in config.

---

# Crafting & Quality

## Why does crafting consume Energy?

Eroded World can assign an Energy cost based on:

- highest recognized input material tier
- recipe difficulty
- predicted Quality

The highest material tier is used.

Ingredient costs are not simply added together.

See:

[[Crafting & Quality]]

---

## What are Crafting Growth skills?

Eroded World 1.1.1 continues to track **Woodworking CG** and **Smelting CG** (normally 0–100 each). They increase through crafting with diminishing returns and contribute to the Energy restored by food.

**Material Mastery** is a separate progression system used to determine crafted equipment Quality.

---

## How is item Quality calculated?

For eligible crafted equipment, the 1.1.1 effective score is approximately:

```text
Material Mastery for the output material
+ (Average explicit input Quality - 1.0) × 15
```

Default thresholds:

```text
Below 20     → Poor
20 to < 60   → Standard
60 or higher → Excellent
```

Woodworking and Smelting CG are **not** added together to calculate item Quality. Values are configurable in `crafting.json`, under `quality.materialMastery`.

---

## Does Quality increase weapon damage or armor strength?

No.

Current Quality primarily modifies:

```text
maximum durability
```

Default durability multipliers:

```text
Poor      ×0.65
Standard  ×1.00
Excellent ×1.40
```

---

## Do normal ingredients count toward input Quality?

**No.** Only ingredients with an **explicit Eroded Quality component** participate in the input-Quality average. Unmarked ingredients are ignored for the average; if none of the ingredients carries Quality, the average is `1.0` (neutral).

For example, an Excellent-quality tool used alongside an ordinary iron ingot and stick contributes an average Quality of `2.0`, not `(2+1+1)/3`.


---

## Why can't I put a Poor item in the Anvil?

Poor Quality items are currently blocked from normal Anvil result generation when Quality integration is enabled.

---

## Does Anvil use reduce Quality?

**Durability repair operations** can degrade Eroded Quality:

```text
Excellent → Standard → Poor
```

Poor equipment cannot be repaired further under the applicable rules. Not every Anvil action is necessarily a durability repair: some non-repair transformations preserve Quality.

---

## Does Smithing increase CG and calculate new Quality?

Smithing does **not** simply use the normal Crafting Table CG pipeline. However, in 1.1.1 it **does** integrate Energy with equipment Quality and Material Mastery. In supported **Diamond → Netherite** upgrades, Netherite Mastery affects preservation of the source Quality:

- Standard requires at least **30 Netherite Mastery** to stay Standard.
- Excellent requires at least **75 Netherite Mastery** to stay Excellent; otherwise it becomes Standard.
- Poor remains Poor.

See [[Crafting & Quality]] for details.

---

## Why do some recipes require XP Level 10?

Current special recipes requiring Vanilla XP Level 10 are:

- Energy Drink
- Energy Stabilizer
- Warding Lamp

The levels are checked but not consumed.

---

## When should an Eroded recipe unlock?

Eroded custom recipes are intended to unlock after the player obtains one of the relevant recipe ingredients.

If the recipe can be crafted but remains permanently locked in the recipe book, verify that the server and client are running the matching corrected Eroded World build for that Minecraft branch.

---

# Loot

## Does Eroded World replace Vanilla chest loot?

No.

Eroded World adds extra loot into random empty slots.

Existing Vanilla/structure loot remains in the chest.

See:

[[Loot System]]

---

## What does `erodedLootChance = 0.5` mean?

For a normal natural chest/barrel, the first open performs one global Eroded roll.

Default:

```text
50%
```

If it fails:

- no Eroded loot is generated
- the container is remembered as searched
- later players do not get another global reroll

---

## Does every player get a private loot chest?

No.

A successfully Eroded-generated container can run the generator once for each player's first open, but everyone sees the same physical shared inventory.

It is not per-player private loot.

---

## Does `maxItemsPerChest = 5` guarantee five Eroded items?

No.

It means:

```text
up to 5 generation attempts
```

An attempt can fail because:

- the selected loot entry fails its own chance
- the randomly selected slot is already occupied

---

## Are loot entry `chance` values selection weights?

No.

Each attempt first randomly selects one entry from the list.

Only then is that entry's own `chance` rolled.

---

## Can I farm Eroded loot by placing my own chests?

No.

Player-placed chests and barrels are tracked and excluded from automatic Eroded generation.

---

## Why can't I break a natural chest before opening it?

Unsearched natural chests/barrels are protected from normal non-OP breaking so their first-open Eroded decision cannot be bypassed by simply destroying the container.

Opening it is still allowed.

---

## What is `/eroded chest`?

It gives an operator a specially tagged chest for custom Eroded loot placement.

Requires:

```text
OP level 2
```

An admin Eroded Loot Chest bypasses the normal first global `erodedLootChance`.

---

## Why are generated tools always Poor Quality?

In the current generator, applicable damageable non-block loot items are assigned:

```text
Poor Quality
```

The loot entry's `quality` field currently exists in config data but is not used by the generator.

---

# Death & Recovery

## What happens to my inventory when I die?

Eroded World tries to capture the normal death drops and store them inside a protected Death Chest.

If a safe Death Chest cannot be created, the system falls back to Vanilla drops instead of silently deleting the inventory.

See:

[[Death System]]

---

## Does the Return Compass go inside the Death Chest?

No.

Return Compass items are excluded from Death Chest storage.

The player receives/uses the compass as the recovery tool.

---

## Who can open my Death Chest?

The Death Chest is owner-protected.

It is not a public Eroded Loot Chest.

---

## How long does my Death Chest last?

By default, protection time is distance-based.

Current defaults:

```text
Minimum: 3 minutes
Maximum: 20 minutes
+0.01 minute per block
```

The distance is measured between the Death Chest and the player's usable respawn location.

---

## Does `chest.protectionTicks = 6000` mean every chest lasts 5 minutes?

Not with the default config.

`chest.protectionTicks` is used only when:

```json
"distanceBased": false
```

With the default:

```json
"distanceBased": true
```

the distance-based settings determine the time.

---

## Does Death Chest time stop while the server is offline?

No.

Expiry uses a persistent wall-clock timestamp.

So normal server restart/offline time does not reset the timer.

---

## What if the Death Chest chunk is unloaded when it expires?

The system does not force-load the chunk.

Cleanup waits until the chunk becomes loaded again.

---

## What happens when I close the Death Chest recovery GUI?

Any items still left in the recovery interface are dropped at the Death Chest location.

The Death Chest, hologram and persistent recovery record are then removed.

So make sure you take what you want before closing the final recovery interface.

---

## What if I have multiple active Death Chests?

The current active-memory selection favors the chest with the greatest stored item count.

It is based on item count, not rarity/value tiers.

---

## What happens to my Energy after death?

Current hard-coded normal death behavior restores:

```text
55% of maximum Energy
```

With the default maximum of 100:

```text
55 Energy
```

---

## Is there Respawn Protection?

Yes.

Default:

```text
30 seconds
```

It can:

- prevent incoming damage
- clear nearby hostile targets
- keep mobs from immediately retargeting the player

If `cancelOnAttack = true`, attacking ends the protection and the triggering attack is rejected.

---

## What is Darkness Break?

With an active Return Compass:

```text
Sneak + Right Click
```

can temporarily reduce visual Darkness.

Defaults:

```text
Duration: 8 seconds
Cooldown: 30 seconds
Maximum Darkness: 0.25
```

By default, a valid active Death Memory is required.

---

## Can the Return Compass be used as a weapon?

Yes, by default.

Current special damage:

```text
8 damage = 4 hearts
```

Cooldown:

```text
13 ticks
```

It can target hostile mobs and players by default.

A valid active Death Memory is required unless config changes that rule.

---

# Configuration

## Where are Eroded World config files?

```text
config/ErodedWorld/
```

Current files:

```text
combat.json
crafting.json
darkness.json
death.json
energy.json
loot.json
territory.json
```

See:

[[Configuration Guide]]

---

## Do I need Cloth Config to edit Eroded World settings?

No.

The current mod uses its own native JSON configuration handling.

---

## How do I reload configs?

Use:

```mcfunction
/eroded reload
```

Requires:

```text
OP level 2
```

---

## What happens if one config file contains invalid JSON?

The reload is transactional.

If any of the seven config files is invalid:

- the invalid file is preserved in an `.invalid` backup
- Eroded World attempts to restore the last valid version
- the reload fails as one transaction
- valid edits in other files are not partially activated during that failed reload

The server keeps using the previous runtime configuration.

---

## Does Eroded World keep config backups?

Yes.

The native system maintains:

```text
.last-good/
```

for validated snapshots.

Malformed administrator files are preserved under:

```text
.invalid/<timestamp>/
```

---

## What happens when a new config key is added in a later Eroded World version?

The current migration system recursively adds missing keys while preserving:

- existing configured values
- unknown legacy keys

So updating the mod should not require deleting all existing config files just to obtain new settings.

---

## Can I write `tru`, `fajse`, `TRUE` or similar values in JSON?

No. :)

Valid JSON boolean literals are exactly:

```json
true
false
```

Invalid literals are rejected by the strict JSON validator.

---

# Commands & Debugging

## How do I see my Energy HUD somewhere else?

Use:

```mcfunction
/eroded icon <position>
```

Available positions include:

```text
left_down
right_down
center_down
left_up
right_up
center_up
```

---

## What does F6 do?

F6 toggles the **Territory Debug Overlay**.

It displays development/debug information for systems such as:

- Territory
- Energy
- Crafting Growth
- Quality prediction

The current overlay is primarily intended for integrated singleplayer testing because it accesses the local singleplayer server.

It is not a normal dedicated-server admin GUI.

---

## Is the F6 Quality prediction always exact?

Not in the currently audited build.

The debug overlay's predicted Quality calculation does not exactly match the real Crafting Quality resolver.

Use the actual crafted result as the source of truth.

---

# Known Current-Build Limitations

The following behaviors were found during the current Wiki/code audit:

- Light Eater currently does not target the Eroded Torch block.
- Warding Lamp dynamic light uses configurable `undergroundY` (`60` by default), while one hostile-targeting check currently uses hard-coded `Y < 50`.
- Cave Collapse validates `stabilizerRadius` up to `32`, but effective radius is capped at `8`.
- Loot entry `quality` is currently ignored; supported generated equipment becomes Poor.
- Disabling `loot.enabled` stops loot generation, but the current Loot break-protection path does not consistently check that switch.
- F6 Quality prediction does not exactly match the real Crafting Quality formula.
- Anvil Quality degradation runs on valid Anvil output take rather than only narrowly detected repairs.

These are implementation notes for the currently audited build, not intended general design rules for all future versions.

---

# Still Need Help?

Use the detailed Wiki pages:

- [[Getting Started]]
- [[Core Systems]]
- [[Energy & Stamina]]
- [[Mining & Collapse]]
- [[Darkness & Atmosphere]]
- [[Territory System]]
- [[Crafting & Quality]]
- [[Loot System]]
- [[Death System]]
- [[Special Items & Blocks]]
- [[Commands]]
- [[Configuration Guide]]
