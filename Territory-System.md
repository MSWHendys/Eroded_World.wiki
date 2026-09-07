# Territory System

The Territory System has two different roles in Eroded World:

1. **Environmental Territory Cells** remember how players affect the world.
2. **Player Territory Claims** protect player-built areas using Territory Anchors.

These systems share the territory configuration file, but they are otherwise independent.

A highly damaged environmental territory does not automatically become a player claim, and placing a Territory Anchor does not reset environmental Threat.

---

# Environmental Territory Cells

The environmental Territory System acts as the memory of the world.

It records local player activity and uses that information for:

- Territory Threat,
- ecosystem degradation and recovery,
- Eroded mob spawning and strength,
- cave-collapse danger,
- long-term environmental consequences.

---

## Territory Cell Size

The world is divided into fixed:

```text
3 × 3 chunk
```

territory cells.

Each cell therefore covers:

```text
48 × 48 blocks
```

horizontally.

All relevant activity inside those nine chunks contributes to the same environmental territory state.

---

# What a Territory Cell remembers

A cell tracks several independent values:

- `mining`
- `pollution`
- `forestation`
- `miningScore`
- recent mining activity,
- last cave-collapse event,
- last real player activity.

These values serve different purposes.

---

# Mining

Player mining contributes to the environmental state in two ways.

Every successfully broken block increases:

```text
miningScore
```

by:

```text
+1
```

This persistent score is primarily used by:

- cave collapses,
- Eroded mob progression,
- some Threat calculation.

Certain underground blocks also contribute additional mining pressure.

Examples:

| Block type | Additional mining value |
|---|---:|
| Ore | `+3` |
| Base stone above Y 0 | `+1` |
| Base stone below Y 0 | `+2` |

In addition, every player-broken block contributes the normal mining activity added by the mining listener.

---

# Mining Score

`miningScore` represents accumulated excavation pressure.

Unlike the normal mining counter, it does not periodically decay by itself.

It is used by several systems, especially Cave Collapse.

For example, with the default configuration:

```text
250 miningScore
```

is the point at which cave collapses can begin.

For more information, see:

[[Mining & Collapse]]

---

# Pollution

Pollution is mainly produced by placing certain blocks.

Current pollution-producing blocks include:

- Furnace
- Blast Furnace
- Smoker
- Campfire
- Fire
- Lava
- Magma Block

Typical contribution:

```text
+2 pollution
```

This happens when the block is placed.

A furnace does not need to be actively smelting for its placement to register the pollution contribution.

---

# Forestation

Forestation represents positive environmental activity.

Current contributions include:

| Block | Forestation |
|---|---:|
| Log | `+2` |
| Sapling | `+1` |

Forestation reduces Territory Threat.

It therefore acts as the positive counterpart to mining and pollution.

---

# Territory Threat

Threat is normalized to:

```text
0.0 – 1.0
```

Default weights:

| Factor | Default |
|---|---:|
| Mining | `0.40` |
| Pollution | `0.50` |
| Forestation | `0.40` |

The basic relationship is approximately:

```text
Threat =
Mining
+ Pollution
- Forestation
+ Mining Score pressure
```

Forestation therefore lowers Threat rather than increasing it.

`miningScore` also contributes an additional Threat component.

The final result is clamped between:

```text
0.0
```

and:

```text
1.0
```

---

# Environmental Decay

The normal:

- mining,
- pollution,
- forestation

counters gradually decay.

The current decay step occurs every:

```text
1200 ticks
```

which corresponds to approximately:

```text
60 seconds
```

of server world time.

Each decay step removes:

```text
1 point
```

from each positive decaying counter.

`miningScore` is separate and does not use this normal decay.

---

# Territory State Pruning

Old inactive Territory Cells do not need to remain stored forever.

State pruning is enabled by default.

```json
"statePruningEnabled": true,
"statePruneIntervalTicks": 6000,
"stateRetentionTicks": 432000
```

The state is checked approximately every:

```text
5 minutes
```

A cell that has had no real player-driven territory activity for the configured retention period can be removed entirely.

Default retention:

```text
432000 ticks
```

or approximately:

```text
6 hours of server world time
```

When the cell is removed, its stored environmental history — including `miningScore` — is forgotten.

> [!NOTE]
> `miningScore` does not gradually decay, but the entire inactive Territory Cell can eventually be pruned.

---

# Ecosystem Degradation

High Territory Threat can visibly damage the environment.

Default degradation threshold:

```text
0.60 Threat
```

Environmental degradation occurs only while the territory has also been mined recently.

The system can transform surface blocks such as:

```text
Grass Block → Dirt
Dirt → Coarse Dirt
Coarse Dirt → Podzol
Moss → Dirt
```

Surface vegetation above the affected block may also be destroyed.

Leaves can also be gradually removed in damaged areas.

This makes heavily exploited territories visibly deteriorate over time.

---

# Ecosystem Recovery

Low-Threat territories can recover.

Default regeneration threshold:

```text
0.30 Threat
```

Recovery occurs after recent mining activity has stopped.

During recovery the system can:

- reduce pollution,
- reduce mining pressure,
- increase forestation,
- regrow grass on dirt and coarse dirt.

Default mining calm-down delay:

```text
1200 ticks
```

or approximately:

```text
60 seconds
```

Recovery therefore does not begin immediately after the player stops mining.

---

# Eroded Mobs

Environmental Territory state also affects Eroded mob spawning.

The current spawn system evaluates:

- local Threat,
- accumulated `miningScore`,
- configured spawn distance,
- mobs already present in the chunk,
- surface/underground restrictions.

Higher Threat makes Eroded encounters more likely.

---

## Mob progression

Eroded mob strength also scales with territory damage.

Default title tiers are:

```text
Forsaken
Eroded
Apocalypse
```

The titles are primarily based on accumulated `miningScore`.

Default boundaries:

```text
up to 250     Forsaken
251–1000      Eroded
above 1000    Apocalypse
```

Threat can additionally influence mob statistics and whether mutated behavior is applied.

Default mutation/buff Threat threshold:

```text
0.40
```

---

# Cave Collapse

Cave Collapse uses the same environmental Territory Cell, but it does **not** simply use the resolved Threat value.

Its main accumulated trigger value is:

```text
miningScore
```

With default settings:

```text
250 miningScore
```

allows collapse checks to begin below:

```text
Y 50
```

See:

[[Mining & Collapse]]

---

# Player Territory Claims

Player Claims are a separate protection system built around:

- **Territory Anchor**
- **Territory Module**

They allow players to protect bases, storage areas and other constructions from unauthorized modification.

---

# Territory Anchor

Internal ID:

```text
eroded:territory_anchor
```

A Territory Anchor defines the center of a player claim.

Placing the Anchor alone does not immediately activate the protected territory.

The Anchor requires a:

```text
Territory Module
```

before it can establish a claim.

---

# Territory Module

Internal ID:

```text
eroded:territory_module
```

Use the Territory Module on an inactive Territory Anchor to begin claim activation.

The Module is consumed when inserted in Survival mode.

Creative players do not consume the Module.

---

# Claim Activation

Default activation delay:

```text
60 seconds
```

After the Module is inserted:

1. the claim is created in a pending state,
2. the Anchor begins stabilizing,
3. the player must wait for the activation delay,
4. the Anchor becomes active,
5. full claim protection begins.

Default configuration:

```json
"playerClaimActivationDelaySeconds": 60
```

Interacting with the Anchor during stabilization informs the player that the claim is still stabilizing.

---

# Claim Size

Default claim radius:

```text
10 blocks
```

The radius is measured from the Territory Anchor in both X and Z directions.

This produces a protected area of:

```text
21 × 21 blocks
```

Default:

```json
"playerClaimRadius": 10
```

The protection is based on horizontal X/Z coordinates.

It is not restricted to a small vertical box.

The claim therefore protects the territory column through all Y levels within its horizontal footprint.

---

# Claim Limit

Default maximum number of claims per player:

```text
4
```

Configuration:

```json
"maxClaimsPerPlayer": 4
```

By default, a player cannot activate additional claims after reaching this limit.

Creative bypass can ignore the normal claim limit.

---

# Claim Overlap

Overlapping player claims are prevented by default.

```json
"preventPlayerClaimOverlap": true
```

This applies to both:

- the owner's existing claims,
- claims owned by other players.

The player receives a warning if a new Territory Anchor would create an overlapping claim.

---

# Connecting Multiple Claims

Multiple Anchors belonging to the same player can form one connected territory.

Claims connect through their sides.

Diagonal corner-only contact does not create a connection.

With the default radius of `10`, the ideal distance between two side-connected Anchors is:

```text
21 blocks
```

This creates two directly adjacent:

```text
21 × 21
```

claim areas.

---

# Placement Hints

The Territory system can display suggested positions for the next Anchor.

For the default radius, the suggested spacing is:

```text
21 blocks
```

from the existing Anchor in the four cardinal directions:

- North
- South
- East
- West

The hint is visual only.

It does not automatically place or reserve another claim.

---

# Connection Tolerance

Connected territories allow a small placement tolerance.

Two same-owner claims can still be considered connected when there are up to:

```text
2 unclaimed blocks
```

between their side boundaries.

This makes connected claims easier to build on uneven terrain.

The perpendicular portions of the claims must still overlap.

Claims touching only diagonally are not connected.

---

# Managing a Territory

After the Territory Anchor becomes active, the owner can interact with it to open the Territory Module management screen.

Only the claim owner can manage it under normal Survival gameplay.

Creative bypass is enabled by default.

The management screen allows the owner to:

- add trusted players,
- remove trusted players,
- configure individual permissions,
- choose whether access applies only to the current Anchor or to connected Anchors.

---

# Trusted Players

A newly added trusted player receives full claim permissions by default.

The owner can then enable or disable individual permissions.

Current permissions are:

| Permission | Allows |
|---|---|
| `BUILD` | Placing blocks |
| `BREAK` | Breaking blocks |
| `CONTAINERS` | Opening protected containers |
| `REDSTONE` | Using protected redstone-related interactions |
| `FIRE` | Fire and fluid-related actions |
| `ENTITIES` | Protected entity interactions |

Trusted access is stored separately for each claim.

---

# Current Anchor vs Connected Area

When managing a trusted player, permissions can be applied to:

```text
Current Anchor
```

or:

```text
All Connected Anchors
```

When connected-area scope is enabled, the system synchronizes that trusted player across all connected claims belonging to the owner.

Permission changes can then be applied throughout the connected territory.

This allows several adjacent Anchors to function like one larger protected base.

---

# Maximum Trusted Players

Each individual claim supports up to:

```text
256 trusted players
```

This is an internal safety limit.

For normal servers this is far above the expected number of trusted players per claim.

---

# Territory Anchor Protection

The Territory Anchor itself receives stronger protection than ordinary blocks inside the claim.

Under normal Survival gameplay:

```text
only the owner can break the Anchor
```

A trusted player's `BREAK` permission does not grant permission to destroy the Territory Anchor itself.

This protects the claim from being dismantled by a trusted player.

---

# Breaking Your Own Anchor

When the owner breaks their Territory Anchor:

- the associated claim is removed,
- the protected territory immediately disappears,
- the inserted Territory Module is returned in Survival mode.

If the inventory is full, the Module is dropped.

Creative mode does not return the consumed Module because Creative does not consume it in the first place.

---

# Creative Bypass

Default:

```json
"claimCreativeBypass": true
```

Creative players can bypass normal player-claim restrictions.

This is intended for administration and building maintenance.

> [!IMPORTANT]
> Player Claims do not use the same OP bypass setting as Spawn Protection.
>
> Being an operator while remaining in Survival mode does not automatically provide the normal claim Creative bypass.

---

# Claim Protection

Active player claims can protect against normal player actions such as:

- block breaking,
- block placement,
- container access,
- fire and fluids,
- redstone interactions,
- entity interaction.

The server can also protect the claimed area against environmental or automated actions including:

- explosions,
- projectile boundary actions,
- mob griefing,
- vehicles,
- fluid flow,
- hopper/inventory automation transfer,
- dispenser/dropper boundary actions.

These additional protections are configured globally rather than as individual trusted-player permission buttons.

---

# Default Player Claim Settings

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

# Spawn Protection

Spawn Protection is the third protection layer configured alongside Territory systems.

It is separate from Player Claims.

Default:

```json
"spawnProtectionEnabled": true,
"spawnProtectionRadius": 64
```

Spawn Protection can prevent actions such as:

- block breaking,
- block placement,
- explosions,
- piston movement,
- fluid movement,
- protected entity interaction,
- inventory automation,
- selected boundary actions.

Unlike player claims, Spawn Protection also has separate bypass options for:

```text
Creative
```

and:

```text
OP
```

Default:

```json
"bypassCreative": true,
"bypassOP": true
```

This means an operator can normally bypass Spawn Protection even while in Survival mode.

This is different from Player Claims.

---

# Three Different Territory Concepts

It is useful to keep the three systems separate:

| System | Purpose |
|---|---|
| **Environmental Territory Cell** | Remembers mining, pollution, forestation and Threat. |
| **Player Territory Claim** | Protects player-owned land using Anchors and Modules. |
| **Spawn Protection** | Protects the server's global spawn area. |

They can exist in the same physical location without replacing each other.

---

# Configuration

All of these systems are configured in:

```text
config/ErodedWorld/territory.json
```

For the complete configuration reference, see:

[[Territory & Ecosystem Config]]

For cave-collapse mechanics, see:

[[Mining & Collapse]]

For Territory commands and debug tools, see:

[[Commands]]

For Territory Anchor and Territory Module recipes, see:

[[Special Items & Blocks]]