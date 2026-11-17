**Eroded World** is built around several interconnected survival systems.

Player actions affect both the character and the surrounding world. Energy limits physical activity, mining changes local territory, darkness makes light important, crafting develops over time, and death creates a recovery challenge instead of simply dropping everything on the ground.

This page provides a high-level overview of the main gameplay systems.

For exact values and configuration options, use the linked Wiki pages.

---

## Energy & Stamina

Energy is the player's main physical resource.

It is controlled by the server and synchronized to the client HUD.

Energy is used by systems such as:

- sprinting
- dodging
- mining
- crafting
- anvil and smithing work

Low Energy also reduces mining speed.

### Default Energy states

| Energy | State |
|---|---|
| 51–100% | Normal |
| 21–50% | Tired |
| 1–20% | Exhausted |
| 0% | Empty / Energy Collapse |

At zero Energy, the player enters a temporary **Energy Collapse**.

During the default collapse:

- sprinting is stopped
- movement speed is reduced
- normal recovery is temporarily interrupted

Mining can still continue at zero Energy by default, but only at the configured critical mining speed.

Energy can recover through:

- passive regeneration
- sleeping
- food
- Energy Drink
- other configured recovery mechanics

The **Energy Stabilizer** temporarily prevents normal Energy consumption.

See:

[[Energy & Stamina]]

[[Energy & Stamina Config]]

---

## Mining Energy

Mining uses a deterministic work-based Energy system.

Blocks are divided into two broad profiles:

- **Hard Blocks**
- **Soft Blocks**

Energy consumption depends on:

- block type
- tool suitability
- tool mining speed

Using the wrong tool on hard blocks can be dramatically more expensive than using the correct tool.

This means Energy management is not only about how much you mine, but also **how efficiently you mine**.

See:

[[Energy & Stamina]]

---

## Darkness & Atmosphere

Darkness is a real gameplay mechanic in Eroded World.

Poorly lit environments can produce:

- strong visual darkness
- heartbeat feedback
- atmospheric pressure
- more dangerous hostile behavior

Light is therefore part of the player's survival equipment rather than only decoration.

Useful light sources include:

- Torches
- Lanterns
- Eroded Torch
- Warding Lamp

### Eroded Torch

The **Eroded Torch** can function as:

- a held rechargeable dynamic light
- a normal placed torch

Its portable-light charge can recover automatically when the torch is not being actively drained.

### Warding Lamp

The **Warding Lamp** has several emergency functions.

While held, it can provide:

- dynamic underground light
- protection against hostile targeting under supported conditions
- suppression of nearby Light Eater behavior
- protection from Cave Collapse

When placed, the Warding Lamp instead releases a one-use defensive blast and destroys itself.

See:

[[Darkness & Atmosphere]]

[[Darkness & Atmosphere Config]]

[[Special Items & Blocks]]

---

## Light Eaters

At dangerous Territory conditions, mutated hostile mobs can gain **Light Eater** behavior.

These mobs search for nearby supported light sources and attempt to destroy or extinguish them.

This makes light management increasingly difficult in heavily damaged territory.

A held Warding Lamp can suppress nearby Light Eater actions.

See:

[[Darkness & Atmosphere]]

---

## Environmental Territory

The world remembers player activity through **Environmental Territory Cells**.

Each cell covers:

```text
3 × 3 chunks
```

or:

```text
48 × 48 blocks
```

A Territory Cell tracks values such as:

- mining
- pollution
- forestation
- `miningScore`
- recent mining activity
- Cave Collapse history

These values influence long-term environmental danger.

---

## Territory Threat

Environmental Territory uses a normalized Threat value:

```text
0.0 – 1.0
```

Threat is influenced primarily by:

- mining pressure
- pollution
- forestation
- accumulated mining pressure from `miningScore`

Forestation reduces Threat.

High Threat can influence:

- Eroded mob spawning
- mob mutation and strength
- ecosystem degradation
- Light Eater danger
- overall local survival pressure

Low-Threat areas can recover over time when player disturbance stops.

See:

[[Territory System]]

[[Territory & Ecosystem Config]]

---

## Ecosystem Degradation & Recovery

Heavily damaged Territory can visibly deteriorate.

Possible effects include:

- Grass Block becoming Dirt
- Dirt becoming Coarse Dirt
- Coarse Dirt becoming Podzol
- Moss becoming Dirt
- vegetation destruction
- leaf degradation

When Threat becomes low enough and recent mining activity has stopped, the ecosystem can begin recovering.

Recovery can:

- reduce mining pressure
- reduce pollution
- increase forestation
- regrow grass

Environmental Territory is therefore not permanently hostile by default, although some accumulated values behave differently from normal decaying pressure.

---

## Mining Score

Every successfully player-broken block increases the Territory Cell's:

```text
miningScore
```

Some mined block types also add additional mining pressure.

`miningScore` is important because it is used by systems such as:

- Cave Collapse progression
- Eroded mob progression
- Territory danger calculations

Unlike the normal mining counter, `miningScore` does not gradually decay by itself.

However, old inactive Territory Cells can eventually be removed by Territory State Pruning when that system is enabled.

See:

[[Territory System]]

---

## Cave Collapse

Deep mining becomes increasingly dangerous as `miningScore` rises.

With the default configuration, Cave Collapse checks can begin after:

```text
250 miningScore
```

when mining at:

```text
Y 50 or below
```

Collapse probability is determined by dedicated `miningScore` tiers.

Cave Collapse does **not** directly use the resolved Territory Threat value as its collapse probability.

### Protection

Collapses can be prevented by:

- correctly placed overhead stabilizer blocks
- a held Warding Lamp

Logs are stabilizers by default.

A valid support must be positioned overhead rather than simply placed somewhere nearby.

### Collapse direction

When mining normally through a tunnel, the collapse is generally generated behind the player.

When digging steeply downward, it can instead form above the player.

Successful collapses can also spawn hostile Eroded encounters.

See:

[[Mining & Collapse]]

---

## Eroded Mobs

Environmental damage affects hostile encounters.

Eroded World can create mutated or special hostile mobs whose danger scales with the surrounding Territory state.

Current progression includes titles such as:

- **Forsaken**
- **Eroded**
- **Apocalypse**

Higher Territory danger can influence:

- spawn probability
- mob statistics
- mutation behavior
- Light Eater behavior

Eroded World also contains special hostile entities with custom behavior.

---

## Player Territory Claims

Player Territory Claims are separate from Environmental Territory.

They protect player-built areas using:

- **Territory Anchor**
- **Territory Module**

Placing an Anchor alone does not immediately create full protection.

The player must insert a Territory Module and wait for the claim to stabilize.

Default values include:

```text
Claim radius: 10 blocks
Protected area: 21 × 21 blocks
Activation time: 60 seconds
Maximum claims per player: 4
```

### Trusted Players

Claim owners can add trusted players and configure individual permissions.

Current permission categories include:

- BUILD
- BREAK
- CONTAINERS
- REDSTONE
- FIRE
- ENTITIES

Permissions can be managed for:

- the current Anchor
- all connected Anchors belonging to the same owner

Multiple adjacent Anchors can therefore form one larger managed territory.

See:

[[Territory System]]

[[Special Items & Blocks]]

---

## Spawn Protection

Eroded World also provides its own Spawn Protection system.

This is separate from:

- Environmental Territory
- Player Territory Claims
- Respawn Protection

Spawn Protection can protect the world's shared spawn area against:

- block breaking
- block placement
- explosions
- fluids
- pistons
- hostile mob activity
- several other griefing or automation actions

Creative and OP bypasses are configurable separately.

See:

[[Territory System]]

[[Territory & Ecosystem Config]]

---

## Crafting & CG Progression

Crafting in Eroded World is connected to player progression.

The mod tracks two main Crafting Growth values:

- **Woodworking CG**
- **Smelting CG**

These improve gradually through supported crafting activity.

CG influences the quality of crafted equipment.

Crafting can also consume Energy depending on the recipe and resulting item.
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

## Item Quality

Supported crafted equipment can receive one of three Quality levels:

- **Poor**
- **Standard**
- **Excellent**

Quality is determined mainly by:

- player CG
- input-item quality

Current Energy does **not** directly determine the resulting Quality.

### Quality effects

Quality currently affects item durability.

Default durability behavior:

| Quality | Durability |
|---|---:|
| Poor | 65% |
| Standard | 100% |
| Excellent | 140% |

Quality does not automatically change weapon attack damage.

### Repairs

Repairing equipment through an anvil can degrade Quality.

The progression is:

```text
Excellent → Standard → Poor
```

Poor-quality equipment cannot be repaired normally through the Eroded anvil system.

This makes high-quality gear valuable, but not permanent.

See:

[[Crafting & Quality]]

---

## Special Crafting Requirements

Selected advanced Eroded World recipes require:

```text
Vanilla XP Level 10
```

Current examples include:

- Energy Drink
- Energy Stabilizer
- Warding Lamp

The XP level is checked but not consumed.

Recipes unlock through the Minecraft recipe book when the player obtains one of the required ingredients.

---

## Eroded Loot

Eroded World can add extra loot to eligible naturally generated chests and barrels.

The system is separate from vanilla loot tables.

A normal eligible world container receives an Eroded Loot roll on its first opening.

Player-placed containers are excluded from random Eroded loot generation.

### Per-player generation

Once a container becomes an Eroded-generated container, each player can trigger its Eroded loot generation once.

The container inventory itself remains shared.

Admin-created Eroded Loot Chests can also use the same per-player generation system.

### Loot Quality

The current loot generator does **not** generate a random mix of Poor, Standard and Excellent equipment.

In the current build, supported damageable non-block loot items receive:

```text
Poor
```

Quality from the Eroded loot generator.

The `quality` field present in `loot.json` is currently not used by the generator.

See:

[[Loot System Config]]

---

## Death & Soul Recovery

Death creates a recovery objective instead of simply leaving normal item drops.

When the Death system successfully captures the player's inventory:

- a **Death Chest** is created near the death location
- the inventory is stored in protected persistent storage
- a hologram marks the remains
- the player receives a **Return Compass**

The Death Chest is protected for a limited recovery period.

Its data is designed to survive server restarts.

See:

[[Death System]]

[[Death & Soul Recovery Config]]

---

## Return Compass

The **Return Compass** points toward the player's active Death Chest.

Normal use can display death information such as:

- coordinates
- remaining recovery time

The compass also has two additional emergency functions.

### Darkness Break

Sneak + Use activates **Darkness Break**.

This temporarily reduces the visual Darkness effect.

### Emergency weapon

While the required death memory is active, the Return Compass can also damage:

- hostile mobs
- players

The feature is configurable in `death.json`.

See:

[[Death System]]

[[Special Items & Blocks]]

---

## Respawn Protection

After death, Eroded World can grant temporary **Respawn Protection**.

Default duration:

```text
600 ticks = 30 seconds
```

The protection helps prevent immediate repeated deaths after respawning.

It can end early under configured conditions, including offensive player actions.

Respawn Protection is separate from global Spawn Protection.

See:

[[Death System]]

---

## Special Items & Blocks

Current Eroded World content includes:

| Item / Block | Main role |
|---|---|
| **Energy Drink** | Fully restores Energy |
| **Energy Stabilizer** | Temporarily prevents Energy consumption |
| **Warding Lamp** | Portable protection, darkness utility and emergency defense |
| **Eroded Torch** | Rechargeable portable and placeable light |
| **Territory Anchor** | Center of a Player Territory Claim |
| **Territory Module** | Activates and manages Territory Claims |
| **Return Compass** | Tracks active death remains and provides emergency abilities |
| **Death Chest** | Stores protected death inventory |
| **Eroded Block** | Decorative block and special crafting component |

See:

[[Special Items & Blocks]]

---

## Configuration

Eroded World uses its own native JSON configuration system.

Main config files:

```text
config/ErodedWorld/energy.json
config/ErodedWorld/crafting.json
config/ErodedWorld/darkness.json
config/ErodedWorld/territory.json
config/ErodedWorld/death.json
config/ErodedWorld/combat.json
config/ErodedWorld/loot.json
```

Configuration supports:

- strict JSON validation
- semantic value validation
- transactional `/eroded reload`
- `.last-good` recovery snapshots
- invalid-config backups
- automatic additive migration of new settings

Cloth Config API / AutoConfig is not used by the current configuration system.

See:

[[Configuration Guide]]

---

## Related Wiki Pages

- [[Getting Started]]
- [[Energy & Stamina]]
- [[Mining & Collapse]]
- [[Darkness & Atmosphere]]
- [[Territory System]]
- [[Crafting & Quality]]
- [[Loot System Config]]
- [[Death System]]
- [[Special Items & Blocks]]
- [[Commands]]
- [[Configuration Guide]]

---

<p align="center">
  <em>"The world is not your enemy, but it is no longer your friend."</em>
</p>
