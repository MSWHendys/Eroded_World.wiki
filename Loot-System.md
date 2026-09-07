# loot.json

Configuration file:

```text
config/ErodedWorld/loot.json
```

This file controls the additional **Eroded Loot** system for eligible chests and barrels.

The system does not replace vanilla loot tables. Instead, it can add extra Eroded World loot when a supported container is opened.

---

# Global Settings

| Setting | Default | Meaning |
|---|---:|---|
| `enabled` | `true` | Enables or disables the Eroded Loot system. |
| `maxItemsPerChest` | `5` | Maximum number of loot-generation attempts made during one Eroded loot generation. |
| `erodedLootChance` | `0.5` | Chance that an unmarked world chest or barrel becomes an Eroded-generated container on its first opening. |

---

## enabled

Default:

```json
"enabled": true
```

When disabled, Eroded World does not add its extra loot to containers.

Vanilla container behavior remains unchanged.

---

# erodedLootChance

Default:

```json
"erodedLootChance": 0.5
```

This is the initial Eroded Loot roll for a normal eligible world container.

With the default value:

```text
0.5 = 50%
```

When an unmarked chest or barrel is opened for the first time:

1. Eroded World checks whether it was placed by a player.
2. Player-placed containers are ignored.
3. A normal world container rolls `erodedLootChance`.
4. If the roll succeeds, the container is marked as Eroded-generated.
5. The Eroded loot generator runs.

If the first roll fails, that normal container does not keep rerolling for future players.

> [!NOTE]
> Admin Eroded Loot Chests and containers already marked as Eroded-generated do not use `erodedLootChance` again.

---

# maxItemsPerChest

Default:

```json
"maxItemsPerChest": 5
```

Despite the setting name, this is currently the maximum number of **generation attempts**, not a guaranteed number of item stacks added to the container.

For every attempt, the generator:

1. randomly selects one entry from the `loot` list,
2. rolls that entry's `chance`,
3. creates a random stack between `1` and `maxStack`,
4. chooses a random inventory slot,
5. inserts the stack only if that slot is empty.

Because of this, the actual number of added stacks can be lower than `maxItemsPerChest`.

An attempt can produce no item when:

- the entry chance fails,
- the item ID is invalid,
- the randomly selected slot is already occupied.

Default maximum:

```text
5 attempts
```

Allowed configuration range:

```text
0–54
```

Setting it to `0` disables actual item generation even if the Eroded Loot system itself remains enabled.

---

# Loot Entries

The `loot` array defines the available Eroded loot entries.

Example:

```json
{
  "item": "minecraft:bread",
  "maxStack": 4,
  "chance": 0.6,
  "quality": false
}
```

Each entry contains:

| Setting | Meaning |
|---|---|
| `item` | Minecraft item identifier. |
| `maxStack` | Maximum randomly generated amount for this entry. |
| `chance` | Acceptance probability after this entry has already been randomly selected. |
| `quality` | Present in the config structure, but currently not used by the loot generator. |

---

# How Entry Selection Works

`chance` is **not a selection weight**.

The current algorithm works in two steps.

## Step 1 – Random entry selection

Every entry in the `loot` list has the same chance of being selected initially.

For example, if the list contains:

```text
50 entries
```

each entry has approximately:

```text
1 / 50
```

chance to be selected for a particular attempt.

## Step 2 – Entry chance

After an entry is selected, its own:

```text
chance
```

value is rolled.

Example:

```json
{
  "item": "minecraft:golden_apple",
  "maxStack": 1,
  "chance": 0.05
}
```

The Golden Apple must first be selected from the complete loot list and then pass its:

```text
5%
```

acceptance roll.

This makes low-`chance` entries significantly rarer.

---

# chance

Valid range:

```text
0.0–1.0
```

Examples:

| Value | Acceptance chance |
|---:|---:|
| `1.0` | 100% |
| `0.8` | 80% |
| `0.5` | 50% |
| `0.1` | 10% |
| `0.01` | 1% |
| `0.0` | Never accepted |

Higher values make the entry more likely to survive its individual chance roll.

They do **not** make the entry more likely to be initially selected from the list.

---

# maxStack

Example:

```json
"maxStack": 4
```

When the entry succeeds, the generated amount is randomly selected between:

```text
1 and maxStack
```

inclusive.

The final amount is also clamped to the item's normal Minecraft maximum stack size.

For example:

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

after the entry has been selected and its chance roll succeeds.

`maxStack` must be at least:

```text
1
```

---

# Default Loot Categories

The default configuration contains a broad survival-oriented loot pool.

| Category | Examples |
|---|---|
| Food | Bread, cooked meat, Apple, Golden Apple |
| Light | Torch, Lantern, Eroded Torch, Warding Lamp |
| Basic materials | Stick, String, Leather, Bone, Coal, Charcoal |
| Wood | Oak, Spruce and Birch Planks |
| Tools | Wooden, Stone and Iron tools |
| Ranged equipment | Bow, Crossbow, Arrows |
| Armor | Leather and Iron armor |
| Valuables | Iron, Gold, Diamond, Emerald |
| Redstone / enchanting | Redstone, Lapis Lazuli, Quartz |
| Utility | Bucket, Flint and Steel, Fishing Rod, Shears |
| Rare items | Enchanted Book, Name Tag, Saddle, Trial Key |
| Eroded items | Territory Module, Territory Anchor, Energy Drink, Energy Stabilizer, Warding Lamp, Eroded Torch |

---

# Default Eroded Items

| Item | Max stack | Chance |
|---|---:|---:|
| `eroded:territory_module` | `1` | `0.05` |
| `eroded:territory_anchor` | `1` | `0.09` |
| `eroded:energy_drink` | `1` | `0.5` |
| `eroded:adrenaline_shot` | `1` | `0.1` |
| `eroded:eroded_lamp` | `1` | `0.01` |
| `eroded:eroded_torch` | `1` | `0.3` |

> [!NOTE]
> `eroded:adrenaline_shot` is the internal ID of the player-facing **Energy Stabilizer**.

---

# Default Entry Examples

## Bread

```json
{
  "item": "minecraft:bread",
  "maxStack": 4,
  "chance": 0.6
}
```

## Torches

```json
{
  "item": "minecraft:torch",
  "maxStack": 32,
  "chance": 0.8
}
```

## Diamond

```json
{
  "item": "minecraft:diamond",
  "maxStack": 1,
  "chance": 0.05
}
```

## Energy Drink

```json
{
  "item": "eroded:energy_drink",
  "maxStack": 1,
  "chance": 0.5
}
```

## Warding Lamp

```json
{
  "item": "eroded:eroded_lamp",
  "maxStack": 1,
  "chance": 0.01
}
```

---

# Quality Behavior

Each `LootEntry` currently contains:

```json
"quality": false
```

However, the current loot generator does **not** read this setting.

Instead, whenever a generated item supports Eroded Crafting Quality, the generator currently applies:

```text
Poor
```

quality automatically.

Quality is currently applicable to damageable non-block items, such as many:

- tools
- weapons
- armor pieces
- other damageable equipment

Block items do not receive loot Quality through this check.

> [!WARNING]
> `loot[].quality` currently has no effect in this build.
>
> Changing it between `true` and `false` does not change generated loot Quality.

This is a current implementation limitation and may be changed in a future version.

See:

[[Crafting & Quality]]

---

# Supported Containers

The Eroded Loot open-handler currently supports:

- Chests
- Double Chests
- Barrels

Double Chests are treated as one logical container for Eroded Loot tracking.

---

# Player-Placed Containers

Normal chests and barrels placed by players are marked as player-placed.

They do **not** receive random Eroded Loot when opened.

This prevents players from repeatedly crafting and placing empty chests to generate free loot.

---

# Normal World Containers

A supported chest or barrel that is not marked as player-placed can be evaluated on its first opening.

The container receives one global:

```text
erodedLootChance
```

roll.

If the roll succeeds, it becomes an Eroded-generated container.

If the roll fails, later players do not receive another initial Eroded-generation roll for that same container.

---

# Eroded-Generated Containers

Once a container has successfully become Eroded-generated, that state is stored persistently.

For a generated container, each player can trigger the Eroded loot generator once.

The same player reopening that container does not trigger another generation.

Because the physical inventory is shared, newly generated loot is added only into currently empty random slots.

---

# Admin Eroded Loot Chests

Administrators can obtain a special Eroded Loot Chest with:

```text
/eroded chest
```

When this marked chest is placed, it is tracked as an Admin Eroded Loot container.

Admin Eroded Loot containers:

- bypass the normal `erodedLootChance`
- run the Eroded loot generator for each player on their first opening
- remember which players have already triggered loot
- use the same `loot` list and `maxItemsPerChest` settings

See:

[[Commands]]

---

# Persistent Tracking

Eroded World stores loot-container metadata in world saved data.

The system remembers information such as:

- player-placed containers
- Admin Eroded Loot containers
- Eroded-generated containers
- players who have already opened a tracked container

This state survives normal server restarts.

Container metadata is also normalized for Double Chests so both halves are treated consistently.

---

# Automatically Added Eroded Entries

During configuration loading and migration, Eroded World checks for several required default mod entries.

If missing, it can automatically append:

```text
eroded:territory_module
eroded:territory_anchor
eroded:energy_drink
eroded:adrenaline_shot
eroded:eroded_lamp
eroded:eroded_torch
```

Existing entries are preserved.

If an item with the same ID is already present, its administrator-defined values are not replaced by the defaults.

This allows older `loot.json` files to gain newly introduced Eroded items without resetting the rest of the custom loot configuration.

---

# Validation

The configuration validates important values before activation.

Current validation includes:

```text
maxItemsPerChest: 0–54
erodedLootChance: 0.0–1.0
loot[].maxStack: minimum 1
loot[].chance: 0.0–1.0
loot[].item: must not be empty
```

Invalid configuration values are rejected by the Eroded World configuration system rather than silently being activated.

See:

[[Configuration Guide]]

---

# Tuning Examples

## Make Eroded containers rarer

Decrease:

```json
"erodedLootChance": 0.25
```

This reduces how often normal world containers become Eroded-generated.

---

## Reduce the amount of extra loot

Decrease:

```json
"maxItemsPerChest": 3
```

Remember that this controls generation attempts, not guaranteed stacks.

---

## Make one item rarer

Decrease its individual chance:

```json
{
  "item": "eroded:energy_drink",
  "maxStack": 1,
  "chance": 0.2
}
```

---

## Disable an entry without deleting it

Set:

```json
"chance": 0.0
```

The entry can still be selected internally, but its acceptance roll will always fail.

For maximum generator efficiency, completely removing unused entries from the list is preferable.

---

## Add a custom item

Example:

```json
{
  "item": "minecraft:obsidian",
  "maxStack": 3,
  "chance": 0.15,
  "quality": false
}
```

Use a valid registered Minecraft or mod item ID.

---

# Related Pages

- [[Special Items & Blocks]]
- [[Crafting & Quality]]
- [[Commands]]
- [[Configuration Guide]]
