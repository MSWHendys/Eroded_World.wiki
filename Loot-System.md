# Loot System

The **Eroded Loot System** adds an additional survival-loot layer to naturally found containers without replacing Minecraft's normal loot system.

It works with:

- chests
- double chests
- barrels
- admin-created Eroded Loot Chests

The system tracks containers persistently so the same world container is not treated as a brand-new discovery every time it is opened.

For configuration values and the complete loot table, see:

[[Loot System Config]]

---

# How Natural Containers Work

A naturally generated chest or barrel is treated as an **unsearched world container** until a player opens it for the first time.

Default Eroded Loot chance:

```text
50%
```

Config:

```json
"erodedLootChance": 0.5
```

On the first open, Eroded World performs one global decision for that physical container.

---

## First Open: Successful Roll

If the roll succeeds:

```text
random <= erodedLootChance
```

the container becomes an:

```text
Eroded-generated container
```

Eroded loot is added to available empty slots.

The container remains marked as Eroded-generated in persistent world data.

---

## First Open: Failed Roll

If the first global roll fails:

- no Eroded loot is generated
- the container is remembered as already searched
- future players do not receive another global Eroded Loot chance

So:

```text
The 50% chance is per natural container,
not per player.
```

There is no later reroll for a normal container whose first Eroded roll failed.

---

# Existing Vanilla Loot Is Not Replaced

Eroded World does **not** clear the chest and rebuild the entire inventory.

The Eroded generator only attempts to insert additional loot into:

```text
random empty slots
```

Existing items remain in the container.

This allows normal Minecraft or structure loot to coexist with Eroded loot.

---

# maxItemsPerChest Is an Attempt Limit

Default:

```json
"maxItemsPerChest": 5
```

This does **not** guarantee five Eroded item stacks.

It means the generator performs at most:

```text
5 generation attempts
```

for that opening.

An attempt can produce nothing.

---

# One Loot Attempt

Each generation attempt currently works like this:

1. randomly choose **one entry** from the configured loot list
2. roll that entry's individual `chance`
3. if successful, choose a random amount from `1` to `maxStack`
4. clamp the amount to the item's real Minecraft stack limit
5. choose one random container slot
6. insert the stack only if that slot is empty

If the selected slot is occupied:

```text
the attempt is lost
```

The generator does not search for another empty slot during that attempt.

---

# Loot Entry Chance Is Not a Weight

Every configured loot entry has an equal chance to be selected by the initial random entry choice.

After selection, its own:

```json
"chance"
```

value is rolled.

So this:

```json
{
  "item": "minecraft:bread",
  "maxStack": 4,
  "chance": 0.6
}
```

does **not** mean bread receives 60% of the loot-table selection weight.

It means:

```text
Bread must first be randomly selected from the entire list,
then it has a 60% chance to pass its own roll.
```

Rare entries are therefore rare because their post-selection success chance is lower.

---

# Generated Containers and Multiple Players

Once a natural container successfully becomes Eroded-generated, its behavior changes.

Each player can trigger Eroded generation:

```text
once per generated container
```

when they open it for the first time.

However, the inventory itself is still shared.

This is **not** a private per-player loot inventory.

Example:

```text
Player A opens an Eroded-generated chest
→ generator runs
→ loot is inserted into the physical chest

Player B later opens the same chest for the first time
→ generator runs again
→ additional loot can be inserted into remaining empty slots
```

Both players see the same physical chest contents.

If the chest is already full, later generation attempts can fail because there are no suitable empty random slots.

---

# Normal Failed Containers Are Different

A naturally generated container whose first global Eroded roll failed does **not** use the per-player generation behavior.

It is permanently treated as:

```text
searched but not Eroded-generated
```

and later players do not get another Eroded roll.

---

# Player-Placed Containers

Normal chests and barrels placed by players are tracked separately.

They are marked as:

```text
player placed
```

and are ignored by automatic Eroded loot generation.

This prevents players from repeatedly crafting and placing containers to farm Eroded loot.

Player-placed containers behave as normal player storage.

---

# Admin Eroded Loot Chest

Operators can create a special pre-tagged chest item with:

```mcfunction
/eroded chest
```

Permission requirement:

```text
OP level 2
```

The command gives a normal Minecraft Chest item carrying Eroded custom data.

When successfully placed, the position is recorded as:

```text
admin placed
```

---

# Admin Chest Behavior

Admin Eroded Loot Chests:

- bypass the normal `erodedLootChance`
- generate Eroded loot for each player's first open
- use the same configured loot table
- use the same generation-attempt logic
- share one physical inventory between all players
- remain protected against normal player breaking

This makes them useful for:

- custom structures
- server events
- exploration rewards
- manually prepared adventure areas

---

# Container Protection

The Loot system protects certain containers from being broken by normal players.

OP level 2 bypasses this protection.

---

## Unsearched Natural Container

Before any player has opened a natural chest/barrel:

```text
non-OP players cannot break it
```

This prevents a player from destroying the container before its first Eroded Loot decision occurs.

Opening the container is still allowed.

---

## Natural Container After Failed Roll

After the first player opens a natural container and its Eroded roll fails:

- it is remembered as searched
- it is no longer treated as an Eroded-generated container
- the Loot system no longer protects it from breaking

---

## Eroded-Generated Container

A natural container whose Eroded roll succeeded remains protected against normal non-OP breaking.

This remains true even after players have opened or emptied it.

---

## Admin Container

An admin-created Eroded Loot Chest is also protected against normal non-OP breaking.

---

# Protection Does Not Mean Locked

Loot-container protection is primarily:

```text
block-break protection
```

It does not prevent players from opening and searching the container.

This is different from a Death Chest, which has its own owner/access rules.

See:

[[Death System]]

---

# Double Chests

Eroded World treats a valid double chest as one logical loot container.

Both physical halves are normalized to one canonical persistent identity.

This prevents:

- rolling each half independently
- generating separate per-player histories for each side
- duplicating the first-open decision

Opening either half therefore refers to the same Eroded Loot state.

---

# Breaking One Half of a Double Chest

If one half of a double chest is removed, Eroded World preserves the shared loot history/status on the surviving half when possible.

This includes information such as:

- player-open history
- player-placed status
- admin status
- Eroded-generated status

The remaining physical chest therefore does not automatically become a brand-new unsearched world chest.

---

# Coordinate Reuse

When a new player container is successfully placed at a position, old Loot metadata for that physical coordinate is cleared before the new placement is classified.

This prevents a newly placed chest from accidentally inheriting the history of an old chest that previously existed at the same coordinates.

---

# Persistent Loot State

Eroded Loot metadata is stored as Minecraft world saved data.

The state remembers:

- which players opened tracked generated/admin containers
- player-placed containers
- admin-placed containers
- successfully Eroded-generated containers

The state survives normal server restarts.

---

# Default Loot Pool

The default table contains a mixture of ordinary survival supplies and rare utility items.

Major categories include:

### Food

Examples:

- Bread
- Cooked Beef
- Cooked Porkchop
- Cooked Chicken
- Apple
- Golden Apple

### Light

- Torch
- Lantern

### Basic Materials

- Stick
- String
- Leather
- Bone
- Coal
- Charcoal

### Wood

- Oak Planks
- Spruce Planks
- Birch Planks

### Tools & Weapons

- Wooden tools
- Stone tools
- Iron tools
- Bow
- Crossbow
- Arrows

### Armor

- Leather armor
- Iron armor

### Valuables

- Iron Ingot
- Gold Ingot
- Diamond
- Emerald
- Redstone
- Lapis Lazuli
- Quartz

### Utility / Rare Items

- Bucket
- Flint and Steel
- Fishing Rod
- Shears
- Enchanted Book
- Name Tag
- Saddle
- Trial Key

---

# Default Eroded World Items

The default loot table also contains Eroded World content.

| Item | Maximum Stack Generated | Entry Chance |
|---|---:|---:|
| Territory Module | `1` | `5%` |
| Territory Anchor | `1` | `9%` |
| Energy Drink | `1` | `50%` |
| Energy Stabilizer | `1` | `10%` |
| Warding Lamp | `1` | `1%` |
| Eroded Torch | `1` | `30%` |

Remember:

```text
Entry Chance is rolled only after that entry was randomly selected.
```

The table above therefore does not represent the direct probability of finding that item in every chest.

---

# Quantity Generation

For a successful entry, generated amount is:

```text
random integer from 1 to maxStack
```

and then limited by the item's normal Minecraft maximum stack size.

Example:

```json
{
  "item": "minecraft:torch",
  "maxStack": 32,
  "chance": 0.8
}
```

can generate:

```text
1–32 Torches
```

after that loot entry is selected and its chance succeeds.

---

# Item Quality in Loot

Damageable non-block items that support Eroded Quality are currently generated as:

```text
Poor Quality
```

Examples can include generated:

- tools
- weapons
- armor
- other supported damageable equipment

Their damage is then reset to:

```text
0
```

so generated equipment starts fully repaired for its resulting maximum durability.

See:

[[Crafting & Quality]]

---

## `quality` Loot-Entry Field

The loot config structure currently contains a field:

```json
"quality": false
```

for each entry type.

However, the current generator does not read this field.

Applicable generated equipment receives:

```text
Poor
```

regardless of that entry setting.

This is a current implementation limitation.

---

# Mutated Mob Drops

Eroded World also has a separate loot mechanic for hostile mobs carrying the:

```text
eroded_mutated
```

tag.

This is **not** controlled by `loot.json`.

After a mutated hostile mob dies, the current code performs three independent rolls:

| Drop | Chance |
|---|---:|
| Rotten Flesh | `75%` |
| Amethyst Shard | `25%` |
| Echo Shard | `10%` |

Because the rolls are independent, one mob can drop:

- none of these extra items
- one item
- multiple extra items

These drops are added on top of normal mob loot behavior.

---

# Disabling the Loot Generator

The main Loot config contains:

```json
"enabled": true
```

When disabled, Eroded loot generation itself stops.

However, there is an important current-build implementation issue:

> The container break-protection handler does not currently check `loot.enabled`.

As a result, disabling the Loot generator can still leave natural unsearched containers protected from normal non-OP breaking.

Because opening them while Loot is disabled does not record the normal first-open state, they can remain protected until the Loot system is enabled again or the implementation is corrected.

This is a code-level limitation of the currently audited build.

---

# What the Loot System Does Not Affect

The container system does not currently process:

- Ender Chests
- Shulker Boxes
- player inventories
- furnaces
- hoppers
- arbitrary modded containers

The automatic handler is specifically built around:

```text
ChestBlock / ChestBlockEntity
BarrelBlock / BarrelBlockEntity
```

Other mods can still place their own loot into normal supported Minecraft chests/barrels independently.

---

# Practical Exploration Flow

For a normal naturally found chest:

```text
1. Find chest
2. Chest cannot be broken before first search by a normal player
3. Open chest
4. Eroded World performs its one global 50% roll
```

If the roll fails:

```text
No Eroded generation
No future reroll
Chest becomes normal from the Loot system's point of view
```

If the roll succeeds:

```text
Eroded generation runs
Chest becomes Eroded-generated
Each new player's first open can run generation again
Shared inventory remains protected from normal breaking
```

---

# Administration

Create an admin Eroded Loot Chest:

```mcfunction
/eroded chest
```

Reload Loot configuration:

```mcfunction
/eroded reload
```

Both require:

```text
OP level 2
```

See:

[[Commands]]

---

# Configuration

Loot settings are stored in:

```text
config/ErodedWorld/loot.json
```

Main settings include:

```json
"enabled": true,
"maxItemsPerChest": 5,
"erodedLootChance": 0.5
```

The entire item pool can be edited by server administrators.

For exact entry syntax, validation and defaults, see:

[[Loot System Config]]

---

# Related Pages

- [[Loot System Config]]
- [[Special Items & Blocks]]
- [[Crafting & Quality]]
- [[Commands]]
- [[Configuration Guide]]
