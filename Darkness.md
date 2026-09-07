# Darkness & Atmosphere

Darkness in **Eroded World** is a real survival condition.

It is designed to make caves, nights and poorly lit environments dangerous even when the player increases normal Minecraft brightness settings.

The system combines:

- server-authoritative darkness detection
- client-side visual darkness
- heartbeat and calm-down audio
- hostile mob reactions to light
- mutated **Light Eater** behavior
- rechargeable Eroded Torch
- Warding Lamp protection
- Return Compass Darkness Break

---

# Server-Side Danger Darkness

The server decides whether the player is currently inside **dangerous darkness**.

The check runs approximately once every:

```text
20 ticks = 1 second
```

At the player's current block position, the server reads:

```text
Block Light
Sky Light
```

and uses the higher of the two values.

Dangerous darkness is active when:

```text
max(Block Light, Sky Light) < 3
```

In other words, the current server danger threshold is:

```text
Light level 0–2
```

The server sends the darkness state to the client only when that state changes.

> [!NOTE]
> The `0–2` server danger threshold is currently part of the code and is not exposed as a separate config option.

---

# Server and Client Roles

The Darkness system is intentionally split between server and client.

## Server

The server decides:

- whether dangerous darkness is active
- mob light behavior
- Light Eater behavior
- Warding Lamp dynamic light
- Eroded Torch dynamic light

## Client

The client handles:

- smooth visual darkness
- local light sampling
- eye adaptation
- heartbeat audio
- calm-down feedback
- optional vignette
- Return Compass Darkness Break visuals

The client cannot decide by itself that the server-side darkness condition is safe.

---

# Visual Darkness

When the server reports dangerous darkness, the client gradually darkens the player's view.

The effect is intentionally smoothed rather than appearing as an instant black overlay.

The visual system combines:

- server darkness state
- local block-light sampling
- light in the player's viewing direction
- sky light
- block light
- eye adaptation smoothing
- configured fade speeds

This creates a stronger effect when the player is actually surrounded by darkness and a softer transition when approaching or leaving light.

---

## Looking Toward Light

The client samples several positions in the direction the player is looking.

This means nearby visible light can influence the local darkness calculation even before the player physically reaches it.

By default the client uses:

```text
6 look-direction samples
```

The samples begin approximately:

```text
1.5 blocks
```

from the player and continue at intervals of:

```text
1.8 blocks
```

The exact behavior is configurable in `darkness.json`.

---

# Darkness Overlay

The main visual effect is a black screen overlay whose opacity depends on the calculated darkness intensity.

Default maximum alpha:

```text
220 / 255
```

The screen therefore becomes extremely dark, but the overlay itself does not use a full `255` alpha by default.

An additional edge vignette is supported but disabled by default.

---

# Darkness Activation Smoothing

The client does not immediately treat every short darkness spike as fully active.

The current system waits for the smoothed darkness intensity to reach the configured entry threshold and remain stable.

Default entry threshold:

```text
0.60
```

The darkness-active state must remain stable for approximately:

```text
20 client ticks
```

before heartbeat-style danger feedback fully latches.

After leaving darkness, a grace period can keep the danger state active briefly.

Default grace period:

```text
80 ticks
```

or approximately:

```text
4 seconds
```

This helps prevent rapid on/off flickering when the player moves along the edge of a light source.

---

# Heartbeat

When dangerous darkness is fully active, the player can hear a Warden-style heartbeat.

Heartbeat is enabled by default.

The heartbeat also checks the local sky light around the player's eyes.

Default safe skylight threshold:

```text
10
```

If skylight is high enough, the heartbeat does not play even if other darkness state data is still transitioning.

---

## Heartbeat Speed

Heartbeat speed depends on the current local darkness intensity.

Default interval range:

```text
40–120 ticks
```

Approximately:

```text
2–6 seconds
```

The darker the surroundings become, the faster the heartbeat can become.

---

## Player Heartbeat Settings

Players can tune their own heartbeat audio with:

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

See:

[[Commands]]

---

# Calm-Down Feedback

When the server reports that the player has left dangerous darkness, Eroded World can play a calm-down breath sound.

The effect is enabled by default.

This gives the player audio confirmation that the dangerous darkness state has ended.

---

# Mob Reactions to Light

Hostile mobs can react to artificial light.

This behavior is enabled by default with:

```json
"mobLightFearEnabled": true
```

The system can make hostile mobs:

- become startled by new light
- clear their current target
- move away from bright areas
- search for darker positions
- temporarily suppress attacks in strong local block light

This light-fear behavior is separate from Territory Threat.

A normal hostile mob does not need to be a Light Eater to react to light.

---

# Light Fear Threshold

Default:

```text
fearLightThreshold = 4
```

A block-light value of at least 4 can trigger supported fear behavior when the environmental conditions are appropriate.

The mob can search for nearby light sources within the configured search radius.

Default search radius:

```text
8 blocks
```

---

# Escape Behavior

When a supported hostile mob becomes startled by light, it can:

- clear its target
- move away from the light source
- search for a darker nearby position

Default escape settings:

```text
escapeSpeed = 1.2
escapeDistance = 5
```

Most hostile `Monster` entities receive these custom light-response goals.

Skeleton-based mobs are currently excluded from the added custom startle/escape AI goals.

---

# Attack Suppression Near Light

Strong block light can also suppress hostile targeting in supported dark environments.

Default suppression threshold:

```text
suppressLightThreshold = 7
```

This protection is not absolute.

The current targeting logic does not suppress the attack when:

- the mob is closer than 4 blocks to the target
- the target recently attacked that mob

This prevents bright light from acting as permanent combat immunity.

---

# Light Eaters

**Light Eater** is the advanced hostile light-destruction mechanic.

Not every hostile mob is a Light Eater.

The current system requires:

1. Darkness system enabled
2. Light Eater enabled
3. a hostile mob carrying the Eroded mutated tag
4. sufficient local Territory Threat
5. a supported light source close to the mob

Default Threat requirement:

```text
0.60
```

See:

[[Territory System]]

---

# Light Eater Search

The Light Eater system checks mutated mobs near active players.

Default check interval:

```text
40 ticks
```

or approximately:

```text
2 seconds
```

Mutated mobs are searched within approximately:

```text
48 blocks
```

of players.

Each Light Eater then searches for a supported light source near itself.

Default search radius:

```text
2 blocks horizontally
```

with approximately:

```text
1 block vertically
```

above and below the mob.

---

# Supported Light Eater Targets

The current implementation recognizes:

- Torch
- Wall Torch
- Soul Torch
- Soul Wall Torch
- Lantern
- Soul Lantern
- Campfire
- Soul Campfire

Campfires can first be extinguished before the complete destruction stage.

---

## Current Eroded Torch Note

In the currently audited build, the Light Eater target list does **not** include:

```text
eroded:eroded_torch
eroded:eroded_wall_torch
```

The Eroded Torch therefore is not currently selected by this specific Light Eater block-target check.

This appears to be an implementation difference worth keeping in mind when comparing behavior between releases.

---

# Light Flicker Stages

Light Eaters do not necessarily destroy a light source immediately.

Default:

```text
flickerStages = 3
```

Each successful Light Eater action advances the light through another warning stage.

During these stages:

- a redstone-torch burnout sound can play
- campfires can become unlit
- the light remains tracked for the next stage

On the final stage:

- the light block is destroyed
- extinguish sound plays
- smoke particles appear
- ash particles appear

This gives the player warning before the light source disappears.

---

# Light Eater Action Limit

To prevent excessive world updates, the system limits the number of Light Eater actions processed during one check.

Default:

```text
maxLightActionsPerTick = 6
```

This is a server-performance safety limit.

---

# Post-Light Pause

When a Light Eater successfully destroys a light source, nearby hostile mobs receive a short light-extinguished memory.

Default configured value:

```text
postLightCooldownTicks = 12
```

During the associated suppression check, nearby mobs can temporarily avoid immediately reacquiring a target.

---

# Warding Lamp

Internal ID:

```text
eroded:eroded_lamp
```

The **Warding Lamp** has several different Darkness-related functions.

It can be:

- held as a rechargeable emergency light
- used to reduce visual Darkness
- used to interfere with hostile targeting
- used to suppress nearby Light Eaters
- used to prevent Cave Collapse
- placed as a one-use monster-clearing device

See:

[[Special Items & Blocks]]

---

# Held Warding Lamp Dynamic Light

When held in either hand, the Warding Lamp can create server-side dynamic light near the player.

Default light level:

```text
15
```

The held lamp activates when the player is considered underground/dark enough.

Default dynamic-light conditions:

```text
Y below 60
OR no direct view of the sky
```

and:

```text
Sky Light <= 7
```

When these conditions are not met, the dynamic light is removed and the lamp does not consume active-light charge.

---

# Warding Lamp Charge

Default lamp duration:

```text
120 seconds
```

While its dynamic light is active, the lamp consumes approximately:

```text
1 second of charge per second
```

When its charge reaches zero, the item is consumed.

The charge is represented through item durability.

---

# Warding Lamp and Visual Darkness

On the client, simply holding the Warding Lamp suppresses the visual Darkness target.

It also increases the local-light calculation used by the Darkness renderer.

This makes the lamp act as a strong personal anti-darkness item while held.

---

# Warding Lamp and Hostile Targeting

The Warding Lamp can prevent hostile entities from acquiring the player as an attack target under supported underground-darkness conditions.

The current targeting protection checks approximately:

```text
Sky Light <= 7
```

and:

```text
Y below 50
OR no direct view of the sky
```

The protection also requires that the player has not already been attacked by a mob.

> [!NOTE]
> The hostile-targeting check currently uses a hard-coded Y value of `50`, while the dynamic-light handler uses the configurable `wardingLamp.undergroundY` value (`60` by default).
>
> These two lamp behaviors therefore do not currently use exactly the same underground threshold.

---

# Warding Lamp and Light Eaters

A held Warding Lamp can completely cancel a nearby Light Eater action.

If a lamp holder is within approximately:

```text
6 blocks
```

of the mutated mob, that mob does not attempt to extinguish a light during that Light Eater check.

This protection does not require the lamp to be placed.

---

# Placing the Warding Lamp

Placing the Warding Lamp activates a separate one-use emergency effect.

The placed lamp:

- plays an explosion sound
- emits Soul particles around nearby monsters
- removes nearby hostile `Monster` entities
- creates an explosion visual effect
- destroys itself

Radius:

```text
8 blocks
```

The block does not remain as a permanent placed lamp.

---

# Eroded Torch

Internal ID:

```text
eroded:eroded_torch
```

The **Eroded Torch** can function as:

- a rechargeable held dynamic light
- a normal placed torch

See:

[[Special Items & Blocks]]

---

# Held Eroded Torch

The Eroded Torch can be held in either hand.

When active, it creates a managed invisible Minecraft light block near the player.

Default light level:

```text
15
```

The temporary light is removed when:

- the player stops holding the torch
- the torch is inactive
- the Darkness system is disabled
- the required environment condition is no longer met
- the dynamic-light position cannot be used safely

The dynamic-light manager tracks its own temporary light blocks so it does not intentionally delete unrelated `minecraft:light` blocks created by maps, commands or other mods.

---

# Eroded Torch Charge

Default:

```text
maxChargeTicks = 2400
```

The current item implementation converts this to approximately:

```text
120 seconds of active held-light time
```

The torch drains approximately:

```text
1 second of charge per active second
```

---

# When Does the Held Torch Drain?

By default:

```json
"drainOnlyInDarkness": true
```

The held torch becomes active when either:

- the configured night-time window is active
- the player is under cover
- skylight is low enough

Default night-time window:

```text
12000–23000
```

Default active skylight maximum:

```text
7
```

So the torch can activate at night even with open sky, or during the day when the player is sufficiently covered/dark.

---

# Eroded Torch Recharge

The Eroded Torch automatically recharges.

Default recharge interval:

```text
20 ticks = 1 second
```

Default recharge amount:

```text
1 charge step
```

With the current charge representation, this is approximately:

```text
+1 second of usable charge per second
```

Inventory torches recharge automatically.

A held torch can also recharge while inactive when:

```json
"rechargeHeldWhenInactive": true
```

is enabled.

---

# Placed Eroded Torch

The Eroded Torch can also be placed like a normal torch.

It supports:

- standing placement
- wall placement

Default placed light level:

```text
15
```

The placed block uses normal block light rather than the held-item dynamic-light manager.

---

# Darkness Break

The **Return Compass** can temporarily limit visual Darkness.

Use:

```text
Sneak + Right Click
```

with a valid active death memory.

Default values:

```text
Duration: 8 seconds
Cooldown: 30 seconds
Maximum visual darkness: 0.25
```

During Darkness Break, the client clamps the relevant visual darkness values to the configured maximum.

It does not permanently change the environment or create block light.

See:

[[Death System]]

---

# Darkness and Territory Threat

The basic player Darkness condition itself is **not** calculated from Territory Threat.

Dangerous player darkness is based primarily on actual block and sky light.

Territory Threat becomes important for advanced hostile behavior such as:

- mutated mobs
- Light Eater activation

This means a low-Threat cave can still be dangerously dark.

Likewise, a high-Threat area can still be visually safe if it is properly illuminated.

---

# Default Gameplay Values

| System | Default |
|---|---:|
| Server danger darkness | `max(block, sky) < 3` |
| Server darkness check | `20 ticks / 1 sec` |
| Client enter threshold | `0.60` |
| Client grace time | `80 ticks / 4 sec` |
| Darkness max alpha | `220 / 255` |
| Vignette | `false` |
| Heartbeat safe skylight | `10` |
| Heartbeat interval | `40–120 ticks` |
| Mob fear light | `4` |
| Mob suppress light | `7` |
| Light search radius | `8` |
| Escape speed | `1.2` |
| Escape distance | `5` |
| Light Eater Threat | `0.60` |
| Light Eater check | `40 ticks / 2 sec` |
| Light Eater radius | `2` |
| Flicker stages | `3` |
| Max Light Eater actions | `6` |
| Warding Lamp duration | `120 sec` |
| Warding Lamp light | `15` |
| Warding Lamp Light Eater protection | `6 blocks` |
| Placed Warding Lamp radius | `8 blocks` |
| Eroded Torch held duration | `~120 sec` |
| Eroded Torch light | `15` |
| Eroded Torch recharge | `~1 sec/sec` |

---

# Configuration

Darkness settings are stored in:

```text
config/ErodedWorld/darkness.json
```

For the complete configuration reference, see:

[[Darkness & Atmosphere Config]]

For special light items, see:

[[Special Items & Blocks]]

For Territory Threat and mutated mobs, see:

[[Territory System]]

For Return Compass Darkness Break, see:

[[Death System]]
