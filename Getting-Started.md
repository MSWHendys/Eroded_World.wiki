The world of **Eroded World** reacts to what players do.

Mining, pollution, darkness, Energy, crafting quality and Territory Threat all affect long-term survival. The safest way to begin is to prepare at spawn, learn the Energy system and avoid damaging one area too quickly.

---

## Spawn Protection

The Overworld spawn is protected by Eroded World's Spawn Protection system.

Default radius:

```text
64 blocks
```

Inside the protected area:

- hostile mobs are prevented from spawning
- hostile mobs that enter the area are pushed away
- hostile mobs cannot normally target players inside the protected spawn
- normal Survival players are protected from damage
- block breaking and block placement are protected by default
- explosions, pistons, fluids and several other griefing actions can also be blocked

Spawn Protection is centered on the world's shared spawn position.

By default, Creative players and server operators can bypass many building restrictions.

> [!NOTE]
> Spawn Protection is separate from Player Territory Claims and Respawn Protection.

Use the protected spawn area to prepare basic tools, food and light sources before travelling farther into the world.

---

## The Wilderness

Outside Spawn Protection, the world becomes significantly more dangerous.

Eroded World continuously tracks player activity through **Environmental Territory Cells**.

Each cell covers:

```text
3 × 3 chunks
```

or:

```text
48 × 48 blocks
```

The world remembers activity such as:

- mining
- pollution
- forestation
- accumulated `miningScore`

These values influence Territory Threat, ecosystem damage, Eroded mobs and Cave Collapse danger.

See:

[[Territory System]]

---

## Mining Changes the World

Every block successfully broken by a player contributes to the Territory Cell's mining activity and increases:

```text
miningScore
```

Some blocks add additional mining pressure.

Examples include:

- ores
- overworld base stone
- Nether base stone

Repeated mining in the same area therefore has long-term consequences.

At the default settings, Cave Collapse checks can begin after:

```text
250 miningScore
```

when mining at:

```text
Y 50 or below
```

Do not wait for a collapse before reinforcing a heavily used mine.

See:

[[Mining & Collapse]]

---

## Pollution

Pollution is mainly created by **placing** pollution-producing blocks.

Examples include:

- Furnace
- Blast Furnace
- Smoker
- Campfire
- Fire
- Lava
- Magma Block

A furnace does not need to be actively smelting for its placement to contribute pollution.

Pollution increases Territory Threat and can contribute to environmental degradation.

---

## Forestation Helps

Not every player action damages the environment.

Placing natural blocks such as:

- Logs
- Saplings

adds **Forestation**.

Forestation reduces Territory Threat and helps counterbalance mining and pollution.

This means rebuilding and planting trees can help an area recover.

---

# Energy

Energy is one of the most important survival resources in Eroded World.

Default maximum:

```text
100 Energy
```

Energy is used by systems such as:

- sprinting
- dodging
- mining
- crafting
- anvil and smithing work

Low Energy also reduces mining speed.

Default Energy states:

| Energy | State | Mining speed |
|---|---|---:|
| 51–100% | Normal | 100% |
| 21–50% | Tired | 50% |
| 1–20% | Exhausted | 10% |
| 0% | Empty | 10% by default |

At zero Energy, the player enters a temporary **Energy Collapse**.

Default Energy Collapse:

```text
Duration: 5 seconds
Movement speed: 50%
```

Sprinting is stopped during the collapse.

After it ends, the player recovers to 1 Energy and normal regeneration can continue.

See:

[[Energy & Stamina]]

---

## Use the Correct Tool

Mining Energy consumption depends on both:

- the type of block
- the tool being used

Hard blocks are much more expensive to mine with the wrong tool.

For example, mining stone by hand can consume far more Energy than using a proper pickaxe.

As a general rule:

- use a pickaxe for stone and ores
- use an axe for wood
- use a shovel or suitable tool for soft blocks
- avoid breaking hard blocks by hand unless necessary

This saves both time and Energy.

---

# Darkness

Darkness in Eroded World is much more dangerous than in vanilla Minecraft.

The client gradually applies a strong visual darkness effect when the player is exposed to sufficiently dark conditions.

The effect is not simply based on whether it is night. The system also evaluates nearby block light, skylight and the surrounding environment.

Always carry a reliable light source.

Good early-game options include:

- Torches
- Lanterns

Later, Eroded World also provides:

- Eroded Torch
- Warding Lamp

The Darkness system can also affect hostile mob behavior.

At high Territory Threat, mutated mobs can gain **Light Eater** behavior and attack nearby light sources.

See:

[[Darkness & Atmosphere]]

---

# Cave Collapse

Deep mining becomes increasingly dangerous as `miningScore` rises.

A collapse is not guaranteed immediately after reaching the threshold, but every eligible block break can begin rolling a collapse chance.

Use tunnel supports before an area becomes heavily mined.

## Correct Support Placement

Logs can act as tunnel stabilizers.

They must be installed **overhead**.

The current system checks approximately:

```text
2–4 blocks above the player's feet
```

Default horizontal stabilizer radius:

```text
8 blocks
```

A log lying on the floor is not a valid overhead support.

When mining a horizontal tunnel, collapses are normally generated behind the player.

When digging steeply downward, the collapse can instead form above the player.

See:

[[Mining & Collapse]]

---

# Crafting Quality

Some crafted equipment receives one of three Quality levels:

- **Poor**
- **Standard**
- **Excellent**

Quality currently affects **durability**.

Default durability multipliers:

| Quality | Durability |
|---|---:|
| Poor | 65% |
| Standard | 100% |
| Excellent | 140% |

A Poor sword therefore does **not** deal less damage simply because it is Poor.

It has reduced maximum durability.

---

## What Determines Quality?

In Eroded World **1.1.1**, equipment Quality is determined mainly by:

- the player's **Material Mastery** for the crafted equipment material;
- the average Quality of **inputs that explicitly carry Eroded Quality**.

Woodworking and Smelting **Crafting Growth (CG)** remain active, but they no longer directly determine equipment Quality. They still contribute to other progression effects, including Energy recovered from food.

Default effective Quality thresholds:

```text
Below 20     → Poor
20 to < 60   → Standard
60 or higher → Excellent
```

The input-Quality modifier can raise or lower the effective score. Ordinary ingredients without an explicit Eroded Quality component do not dilute the input average. Material Mastery grows as you craft applicable equipment, and the preview can help estimate the result.

Current Energy does not directly determine Quality; being fully rested does not automatically give Excellent equipment.

See [[Crafting & Quality]] and [[Crafting & Quality Config]].

---

# Crafting Uses Energy

Although Energy does not directly determine item Quality, crafting itself can consume Energy.

The cost depends on factors such as:

- recipe materials
- recipe difficulty
- predicted Quality

If the player cannot afford the required Energy, the crafting action can be blocked.

This means it is still a good idea to recover Energy before doing a large amount of crafting.

---

# Special Recipes

Some Eroded World recipes require the player to have at least:

```text
Vanilla XP Level 10
```

These currently include:

- Energy Drink
- Energy Stabilizer
- Warding Lamp

The XP levels are checked but are **not consumed**.

Eroded World recipes are unlocked through the recipe book when the player obtains one of their required ingredients.

See:

[[Special Items & Blocks]]

---

# Player Territory Claims

Once you begin building a permanent base, consider protecting it with the Player Territory Claim system.

You will need:

1. **Territory Anchor**
2. **Territory Module**

Place the Territory Anchor and use the Territory Module on it.

Default activation time:

```text
60 seconds
```

Default claim radius:

```text
10 blocks
```

which creates a protected area of:

```text
21 × 21 blocks
```

A player can own up to:

```text
4 claims
```

by default.

Trusted players can be granted individual permissions for building, breaking, containers, redstone, fire and entities.

See:

[[Territory System]]

---

# Death and Recovery

Death does not simply leave the player's inventory on the ground.

When the Death System successfully creates a Death Chest:

- the inventory is stored in the Death Chest
- the chest is protected for a limited time
- the player receives a Return Compass
- the compass points back toward the active death location

The Return Compass can also provide emergency abilities while the death memory remains active.

See:

[[Death System]]

---

# Beginner Survival Checklist

Before travelling far from spawn:

- bring food
- bring several light sources
- use the correct tools
- watch your Energy HUD
- avoid exhausting one mining area too quickly
- reinforce deep mines with overhead logs
- pay attention to environmental degradation
- do not assume current Energy determines Crafting Quality
- protect a permanent base with Territory Anchors
- keep track of your Return Compass after death

---

# Recommended First Steps

A simple early-game progression is:

1. Gather wood and basic food near spawn.
2. Craft normal Minecraft tools and several torches.
3. Leave spawn with enough supplies to return safely.
4. Mine using the correct tools to reduce Energy consumption.
5. Avoid concentrating all mining and pollution in one Territory Cell.
6. Add overhead log supports when developing a deep mine.
7. Improve Woodworking and Smelting CG through normal crafting.
8. Unlock and craft Eroded World utility items as their ingredients become available.
9. Establish a permanent base.
10. Protect the base with a Territory Anchor and Territory Module.

---

# Related Pages

- [[Energy & Stamina]]
- [[Mining & Collapse]]
- [[Territory System]]
- [[Darkness & Atmosphere]]
- [[Crafting & Quality]]
- [[Special Items & Blocks]]
- [[Death System]]
