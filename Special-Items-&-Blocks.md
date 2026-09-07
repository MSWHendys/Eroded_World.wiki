# Special Items & Blocks

Eroded World adds several custom items and blocks tied directly to its survival systems.

These items are used for:

- Energy recovery
- Darkness survival
- Death recovery
- Territory protection
- Special crafting

---

## Quick Reference

| Item / Block | ID | Main purpose |
|---|---|---|
| **Energy Drink** | `eroded:energy_drink` | Fully restores Energy |
| **Energy Stabilizer** | `eroded:adrenaline_shot` | Temporarily prevents Energy consumption |
| **Warding Lamp** | `eroded:eroded_lamp` | Darkness protection, portable light and emergency defense |
| **Eroded Torch** | `eroded:eroded_torch` | Rechargeable portable and placeable light |
| **Territory Anchor** | `eroded:territory_anchor` | Defines a Player Territory Claim |
| **Territory Module** | `eroded:territory_module` | Activates and manages a Territory Anchor |
| **Return Compass** | `eroded:death_compass` | Tracks active death remains and provides emergency abilities |
| **Death Chest** | `eroded:death_ender_chest` | Stores the player's inventory after death |
| **Eroded Block** | `eroded:eroded_block` | Decorative block and crafting component |

---

## Recipe Unlocks

Eroded World recipes use the Minecraft recipe book.

Obtaining **any one of the required ingredients** unlocks the corresponding Eroded World recipe.

The player does not need to collect every ingredient before the recipe becomes visible.

---

# Energy Drink

Internal ID:

```text
eroded:energy_drink
```

The **Energy Drink** is an emergency Energy recovery item.

When consumed, it restores Energy directly to the configured maximum.

With the default Energy configuration:

```text
Energy → 100
```

The drink cannot normally be consumed while Energy is already full.

---

## Crafting Requirement

Crafting an Energy Drink requires:

```text
Vanilla XP Level 10
```

The XP levels are **not consumed**.

The player only needs to have at least Level 10 when taking the crafted item.

### Recipe

| | | |
|---|---|---|
| Sugar |  | Orange Dye |
|  | Apple |  |
| Water Bucket |  | Glass |

Output:

```text
1 × Energy Drink
```

### Stack Size

```text
16
```

See:

[[Energy & Stamina]]

---

# Energy Stabilizer

Visible name:

```text
Energy Stabilizer
```

Internal ID:

```text
eroded:adrenaline_shot
```

The internal item ID still uses the historical `adrenaline_shot` name.

When consumed, the Energy Stabilizer temporarily prevents normal Energy-consuming actions from reducing the player's Energy.

Default duration:

```text
120 seconds
```

or:

```text
2 minutes
```

The duration is configured in:

```text
config/ErodedWorld/energy.json
```

under:

```text
server.adrenalineShot.immunitySeconds
```

---

## Crafting Requirement

Requires:

```text
Vanilla XP Level 10
```

XP is not consumed.

### Recipe

| | | |
|---|---|---|
| Sugar |  | Light Blue Dye |
|  | Golden Apple |  |
| Water Bucket |  | Glass |

Output:

```text
1 × Energy Stabilizer
```

See:

[[Energy & Stamina]]

---

# Warding Lamp

Internal ID:

```text
eroded:eroded_lamp
```

The **Warding Lamp** is a powerful emergency survival tool.

It has two very different uses:

1. **Holding the lamp**
2. **Placing the lamp**

---

## Holding the Warding Lamp

The lamp can be held in either:

- main hand
- off hand

In sufficiently dark underground conditions, it creates dynamic light around the player.

Default light level:

```text
15
```

Default environment settings include:

```text
undergroundY = 60
skyLightMax = 7
lightLevel = 15
```

---

## Lamp Duration

The Warding Lamp has limited charge.

Default operating time:

```text
120 seconds
```

The remaining charge is represented by item durability.

While the lamp is actively producing its protective light, charge is gradually consumed.

When all charge is exhausted, the lamp is consumed.

---

## Protection from Hostile Mobs

While held under the required darkness conditions, the Warding Lamp can interfere with hostile mob targeting.

This can make it harder for hostile creatures to acquire the player as a target.

The protection is not absolute and does not guarantee permanent immunity after combat has already started.

---

## Protection from Light Eaters

Holding a Warding Lamp can suppress nearby Light Eater activity.

A mutated mob attempting to destroy or extinguish nearby light sources can be blocked when a player holding the Warding Lamp is close enough.

Approximate protection distance:

```text
6 blocks
```

---

## Cave Collapse Protection

Holding the Warding Lamp in either hand can prevent a triggered Cave Collapse.

When this happens:

- the physical collapse is cancelled
- protective particles appear
- a special sound is played
- the player receives feedback
- the Territory Cell receives its normal collapse cooldown

The lamp does **not** reset accumulated `miningScore`.

See:

[[Mining & Collapse]]

---

## Placing the Warding Lamp

Placing the Warding Lamp activates a completely different emergency ability.

The placed lamp immediately releases a defensive blast.

It:

- plays an explosion sound
- creates Soul particles
- creates an explosion visual effect
- removes nearby hostile monsters

Radius:

```text
8 blocks
```

After activating:

```text
The Warding Lamp destroys itself.
```

It does not drop back as an item.

> [!WARNING]
> Placing the Warding Lamp is a one-use emergency action.

---

## Warding Lamp Recipe

Requires:

```text
Vanilla XP Level 10
```

### Recipe

| | | |
|---|---|---|
|  | Eroded Block |  |
| Oak Log | Soul Lantern | Shield |
|  | TNT |  |

Output:

```text
1 × Warding Lamp
```

See:

[[Darkness & Atmosphere]]

---

# Eroded Torch

Internal ID:

```text
eroded:eroded_torch
```

Wall block ID:

```text
eroded:eroded_wall_torch
```

The Eroded Torch can be used as:

1. a portable held light
2. a normal placed torch

There is no separate Wall Torch item.

---

## Holding the Eroded Torch

The Eroded Torch can be held in:

- main hand
- off hand

When active, it produces dynamic light around the player.

Default light level:

```text
15
```

Default maximum charge:

```text
2400 ticks
```

This corresponds to approximately:

```text
120 seconds
```

of active portable-light time.

---

## Darkness-Only Drain

By default:

```json
"drainOnlyInDarkness": true
```

The portable torch therefore consumes charge only when its dynamic light is actually required.

The darkness check includes factors such as:

- time of day
- cover above the player
- skylight level

Default maximum skylight:

```text
7
```

---

## Recharging

The Eroded Torch automatically recharges.

Default recharge behavior is approximately:

```text
+1 second of charge per second
```

Torches stored in the player's inventory can recharge automatically.

A held torch can also recharge while inactive when:

```json
"rechargeHeldWhenInactive": true
```

is enabled.

The durability bar represents the remaining charge.

---

## Placing the Eroded Torch

The Eroded Torch can also be placed like a normal Minecraft torch.

It supports:

- floor placement
- wall placement

Default placed light level:

```text
15
```

Breaking the placed block returns:

```text
eroded:eroded_torch
```

---

## Eroded Torch Recipe

| | | |
|---|---|---|
|  | Iron Ingot |  |
|  | Torch |  |
|  | Iron Ingot |  |

Output:

```text
1 × Eroded Torch
```

---

# Territory Anchor

Internal ID:

```text
eroded:territory_anchor
```

The **Territory Anchor** defines the center of a Player Territory Claim.

Placing the Anchor alone does not activate protection.

The Anchor must receive a:

```text
Territory Module
```

before the claim can become active.

---

## Claim Activation

Using a Territory Module on an inactive Territory Anchor starts the stabilization process.

Default activation delay:

```text
60 seconds
```

After stabilization:

- the claim becomes active
- Territory protection begins
- the owner can use the Anchor to manage the territory

An active Territory Anchor emits light.

Default active light level:

```text
10
```

An inactive Anchor emits no light.

---

## Claim Size

Default radius:

```text
10 blocks
```

This produces a protected horizontal area of:

```text
21 × 21 blocks
```

See:

[[Territory System]]

---

## Territory Placement Hints

Holding either a:

- Territory Anchor
- Territory Module

for approximately:

```text
5 seconds
```

activates placement hints when the player already owns an active claim.

Particles show suggested positions for another connected Anchor.

With the default radius, suggested Anchor spacing is:

```text
21 blocks
```

The hints are visual only.

They do not reserve territory or automatically create another claim.

---

## Territory Anchor Recipe

| | | |
|---|---|---|
| Iron Ingot | Eroded Block | Iron Ingot |
| Emerald | Amethyst Shard | Emerald |
| Iron Ingot | Redstone | Iron Ingot |

Output:

```text
1 × Territory Anchor
```

---

# Territory Module

Internal ID:

```text
eroded:territory_module
```

The **Territory Module** activates a Territory Anchor.

Use it directly on an inactive Anchor.

In Survival mode:

```text
1 Territory Module is consumed
```

when activation begins.

In Creative mode, the Module is not consumed.

---

## Territory Management

After the Territory Anchor has activated, interacting with it opens the Territory management interface.

The owner can manage:

- trusted players
- individual permissions
- permissions for the current Anchor
- permissions across connected Anchors

Current permission categories include:

```text
BUILD
BREAK
CONTAINERS
REDSTONE
FIRE
ENTITIES
```

See:

[[Territory System]]

---

## Territory Module Recipe

| | | |
|---|---|---|
| Redstone | Iron Ingot | Redstone |
| Amethyst Shard | Lever | Amethyst Shard |
| Redstone | Emerald | Redstone |

Output:

```text
1 × Territory Module
```

---

# Return Compass

Visible name:

```text
Return Compass
```

Internal ID:

```text
eroded:death_compass
```

The Return Compass is part of the Death Recovery system.

It has no normal Survival crafting recipe.

When Eroded World successfully creates a player's Death Chest, the player receives a Return Compass for the active death memory.

---

## Tracking Death Remains

The compass points toward the player's active Death Chest.

Its target is maintained by the server.

If a valid Death Chest survives a server restart, the stored death-memory data is restored and the Return Compass can be restored when the player reconnects.

The compass disappears when its active death target:

- expires
- is resolved
- no longer exists

---

## Death Information

Normal right-click displays information about the current death target.

This can include:

- remaining recovery time
- X coordinate
- Y coordinate
- Z coordinate

If no active death target exists, the compass reports that there is nothing to track.

---

## Darkness Break

Use:

```text
Sneak + Right Click
```

with the Return Compass to activate **Darkness Break**.

Default values:

```text
Duration: 8 seconds
Cooldown: 30 seconds
Maximum darkness: 0.25
```

By default, Darkness Break requires an active death memory.

The ability temporarily reduces the visual Darkness effect around the player.

---

## Return Compass as a Weapon

The Return Compass can also be used as an emergency weapon while an active death memory exists.

Default damage:

```text
8 damage
```

or:

```text
4 hearts
```

Default attack cooldown:

```text
13 ticks
```

By default, it can damage:

- hostile mobs
- players

It does not normally damage passive living entities.

Default configuration requires an active death memory:

```json
"requireActiveDeathMemory": true
```

See:

[[Death System]]

---

# Death Chest

Visible name:

```text
Death Chest
```

Internal ID:

```text
eroded:death_ender_chest
```

The internal ID keeps the historical `death_ender_chest` name, but the player-facing name is **Death Chest**.

There is no normal Survival crafting recipe.

The Death System creates the block automatically when it successfully captures a player's inventory after death.

---

## Stored Inventory

When a Death Chest is successfully created:

- the player's inventory is moved into protected Death Chest storage
- the physical Death Chest is placed near the death location
- the player receives a Return Compass
- a hologram is created above the remains

The system is designed to survive server restarts.

---

## Ownership and Protection

While the Death Chest is active:

- the owner can access it
- other players cannot normally open it
- other players cannot normally break it

The owner can recover stored items through the Death Chest interface.

---

## Death Chest Lifetime

The lifetime is based primarily on the distance between:

```text
Death location
```

and:

```text
Respawn location
```

Default values:

```text
Minimum: 3 minutes
Maximum: 20 minutes
+0.01 minute per block
```

When the lifetime expires:

- stored contents are dropped into the world
- the Death Chest block is removed
- the hologram is removed
- persistent Death Chest data is cleared

See:

[[Death System]]

---

# Eroded Block

Internal ID:

```text
eroded:eroded_block
```

The **Eroded Block** is both:

- a decorative block
- a crafting component

It is used in advanced recipes including:

- Warding Lamp
- Territory Anchor

---

## Visual Variants

The Eroded Block has:

```text
24 visual variants
```

Use:

```text
Sneak + Right Click
```

on a placed Eroded Block to cycle through the variants.

After the final variant, it returns to the first one.

Changing the variant still respects normal protection systems such as:

- Spawn Protection
- Player Territory Claims

---

## Eroded Block Recipe

| | | |
|---|---|---|
| Cobblestone | Cobblestone | Cobblestone |
| Cobblestone | Lapis Lazuli | Cobblestone |
| Cobblestone | Diamond | Cobblestone |

Output:

```text
1 × Eroded Block
```

---

# XP Level Requirements

Only selected special recipes require Vanilla XP Level 10.

| Item | Required XP Level |
|---|---:|
| Energy Drink | 10 |
| Energy Stabilizer | 10 |
| Warding Lamp | 10 |
| Eroded Torch | None |
| Territory Anchor | None |
| Territory Module | None |
| Eroded Block | None |

XP levels are checked when taking the crafted output.

They are not consumed.

---

# Related Pages

- [[Energy & Stamina]]
- [[Darkness & Atmosphere]]
- [[Darkness & Atmosphere Config]]
- [[Territory System]]
- [[Territory & Ecosystem Config]]
- [[Death System]]
- [[Death & Soul Recovery Config]]
- [[Crafting & Quality]]