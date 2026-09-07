# combat.json

Configuration file:

```text
config/ErodedWorld/combat.json
```

This file controls Eroded World's movement-related Energy systems:

- sprint Energy drain
- minimum sprint Energy
- custom dodge
- dodge cooldown and distance

The actual Energy pool, regeneration and Energy Collapse are configured separately in:

```text
config/ErodedWorld/energy.json
```

See:

[[Energy & Stamina]]

[[Energy & Stamina Config]]

---

# Global Settings

Default:

```json
{
  "enabled": true,
  "debug": false
}
```

| Setting | Default | Meaning |
|---|---:|---|
| `enabled` | `true` | Master switch for Eroded World's sprint-Energy and dodge handlers. |
| `debug` | `false` | Reserved combat debug option. It is present in the current config, but the current combat handlers do not actively use it. |

---

## enabled

When:

```json
"enabled": false
```

Eroded World's custom combat/movement processing is disabled.

This currently disables:

- sprint Energy drain from `combat.json`
- custom dodge processing

It does **not** disable the main Energy system itself.

To disable Energy globally, use:

```text
energy.json
```

and:

```json
"server": {
  "enabled": false
}
```

---

# Sprint

Default configuration:

```json
"sprint": {
  "enabled": true,
  "drainIntervalTicks": 10,
  "energyPerInterval": 1,
  "minEnergyToSprint": 2,
  "stopSprintWhenEmpty": true
}
```

---

## Sprint Settings

| Setting | Default | Meaning |
|---|---:|---|
| `sprint.enabled` | `true` | Enables Eroded Energy handling while sprinting. |
| `sprint.drainIntervalTicks` | `10` | Number of sprinting ticks between Energy drains. |
| `sprint.energyPerInterval` | `1` | Energy consumed each drain interval. |
| `sprint.minEnergyToSprint` | `2` | Energy threshold below which the sprint handler stops normal sprint processing. |
| `sprint.stopSprintWhenEmpty` | `true` | Stops sprinting when Energy falls below `minEnergyToSprint`. |

---

# Default Sprint Cost

Minecraft normally runs at:

```text
20 ticks per second
```

Default drain interval:

```text
10 ticks = 0.5 second
```

Default Energy cost:

```text
1 Energy every 0.5 second
```

This corresponds to approximately:

```text
2 Energy per second
```

during continuous sprinting.

---

# Sprint Exemptions

The sprint Energy handler does not drain Energy from players who are:

- in Creative-style `instabuild`
- flying
- Spectators
- using Elytra fall-flying

The player's sprint counter is reset while one of these exemptions applies.

---

# minEnergyToSprint

Default:

```json
"minEnergyToSprint": 2
```

When the player's current Energy falls below this value, the sprint handler stops its normal drain cycle.

With the default:

```json
"stopSprintWhenEmpty": true
```

the server also forcibly ends sprinting.

For example:

```text
Energy = 2
```

still allows the normal sprint handler to continue.

When Energy becomes:

```text
Energy = 1
```

the player is below the configured minimum and sprinting is stopped.

---

# stopSprintWhenEmpty

Default:

```json
"stopSprintWhenEmpty": true
```

Despite the historical name, this setting is checked when Energy falls below:

```text
minEnergyToSprint
```

not only when Energy is literally zero.

If set to:

```json
"stopSprintWhenEmpty": false
```

the combat sprint handler does not forcibly end sprinting below the minimum threshold.

It also stops applying further sprint Energy drain while below that threshold.

> [!NOTE]
> A real **Energy Collapse** is separate.
>
> During Energy Collapse, Eroded World's Energy movement system forcibly stops sprinting server-side regardless of this combat setting.

---

# Sprint and Energy Collapse

When Energy reaches:

```text
0
```

the player enters Energy Collapse according to `energy.json`.

During Collapse:

- sprinting is forcibly stopped
- movement speed is reduced
- the player remains collapsed for the configured duration

Default:

```text
Collapse duration: 5 seconds
Movement speed: 50%
```

See:

[[Energy & Stamina]]

---

# Dodge

Default configuration:

```json
"dodge": {
  "enabled": true,
  "cooldownTicks": 60,
  "energyCost": 15,
  "maxDistance": 2.8,
  "stepSize": 0.25,
  "allowBackward": true,
  "allowSideways": true
}
```

---

## Dodge Settings

| Setting | Default | Meaning |
|---|---:|---|
| `dodge.enabled` | `true` | Enables the custom dodge mechanic. |
| `dodge.cooldownTicks` | `60` | Minimum time between successful dodges. |
| `dodge.energyCost` | `15` | Energy required for one successful dodge. |
| `dodge.maxDistance` | `2.8` | Maximum horizontal dodge distance in blocks. |
| `dodge.stepSize` | `0.25` | Collision-search step used while looking for a safe destination. |
| `dodge.allowBackward` | `true` | Allows backward dodge using a double-tap of `S`. |
| `dodge.allowSideways` | `true` | Allows sideways dodge using a double-tap of `A` or `D`. |

---

# How to Dodge

Dodge does not currently use a dedicated keybind.

It is triggered by quickly double-tapping a movement key:

```text
W W = forward dodge
S S = backward dodge
A A = left dodge
D D = right dodge
```

The second press must occur within approximately:

```text
250 ms
```

of the first press.

When a dodge input is detected, normal sprinting is briefly suppressed for approximately:

```text
400 ms
```

to prevent the double-tap from immediately turning into a sprint.

---

# Dodge Cooldown

Default:

```json
"cooldownTicks": 60
```

At 20 ticks per second:

```text
60 ticks = 3 seconds
```

The cooldown is stored only after a **successful** dodge.

A failed dodge does not consume the cooldown.

Examples of failed dodges include:

- not enough Energy
- no collision-safe destination
- disabled backward/sideways direction
- dodge disabled

---

# Dodge Energy Cost

Default:

```json
"energyCost": 15
```

The Energy cost is charged only after a safe destination has been found.

If the player cannot afford:

```text
15 Energy
```

the dodge does not occur.

The Energy system's temporary immunity also applies to dodge Energy consumption.

For example, while an active Energy Stabilizer immunity is valid, the player can satisfy the Energy check without reducing their Energy.

A player in Energy Collapse cannot dodge because collapsed Energy state cannot afford normal Energy-consuming work.

---

# Dodge Distance

Default maximum:

```json
"maxDistance": 2.8
```

The server never blindly teleports the player the full configured distance.

Instead, it searches progressively from the current position toward the requested direction.

The final dodge destination is the farthest collision-safe position found before an obstacle.

This means a dodge toward a nearby wall can result in:

- a shorter dodge
- no dodge at all

depending on available space.

---

# Dodge Collision Search

Default:

```json
"stepSize": 0.25
```

The server tests the player's bounding box at repeated horizontal positions.

Conceptually:

```text
0.25
0.50
0.75
1.00
...
up to 2.80 blocks
```

The last collision-free position becomes the dodge target.

Smaller values provide more precise collision checking.

Larger values reduce the number of checks but can make safe-position selection less precise.

---

# Dodge Is Horizontal

The current dodge changes:

- X
- Z

position.

It keeps the player's current:

```text
Y
```

coordinate.

Dodge therefore does not intentionally:

- jump upward
- drop downward
- climb over vertical obstacles

It is a horizontal evasive movement.

---

# Direction Restrictions

## Backward Dodge

Default:

```json
"allowBackward": true
```

Disable backward dodge with:

```json
"allowBackward": false
```

Double-tapping `S` will then no longer perform a dodge.

---

## Sideways Dodge

Default:

```json
"allowSideways": true
```

Disable left/right dodge with:

```json
"allowSideways": false
```

Double-tapping `A` or `D` will then no longer perform a dodge.

Forward dodge remains available as long as the main dodge system is enabled.

---

# Server Validation

Dodge requests are validated server-side.

The server accepts only the four expected cardinal movement requests:

- forward
- backward
- left
- right

Malformed arbitrary movement vectors are rejected.

The server also:

- checks collision
- checks cooldown
- checks direction permissions
- verifies Energy
- performs the actual teleport

The client therefore cannot decide the final dodge distance or bypass the configured Energy cost on its own.

---

# Packet Rate Protection

The dodge networking path also uses Eroded World's server packet guard.

Repeated malformed or excessive requests are dropped before the more expensive collision scan runs.

This is an internal protection mechanism and has no normal gameplay setting in `combat.json`.

---

# Configuration Validation

The current native config system validates:

```text
sprint.drainIntervalTicks >= 1
sprint.energyPerInterval >= 0
sprint.minEnergyToSprint >= 0

dodge.cooldownTicks >= 0
dodge.energyCost >= 0
dodge.maxDistance = 0.0–16.0
dodge.stepSize = 0.05–4.0
```

Invalid values are rejected during loading or:

```mcfunction
/eroded reload
```

See:

[[Configuration Guide]]

---

# Tuning Examples

## Make sprint cheaper

Increase the interval:

```json
"drainIntervalTicks": 20
```

With:

```json
"energyPerInterval": 1
```

this changes the default drain from approximately:

```text
2 Energy / second
```

to:

```text
1 Energy / second
```

Alternatively, lower `energyPerInterval`.

---

## Make sprint more restrictive

Increase:

```json
"minEnergyToSprint": 10
```

The player will stop sprinting earlier as Energy falls.

---

## Allow sprinting below the Energy threshold

Set:

```json
"stopSprintWhenEmpty": false
```

The combat sprint handler will no longer forcibly stop sprinting below `minEnergyToSprint`.

Remember that a true Energy Collapse still stops sprinting separately.

---

## Make dodge cheaper

Decrease:

```json
"energyCost": 10
```

---

## Make dodge available more often

Decrease:

```json
"cooldownTicks": 40
```

This gives a cooldown of approximately:

```text
2 seconds
```

> [!IMPORTANT]
> Decreasing `cooldownTicks` makes dodge **less restrictive**.
>
> Increasing the cooldown makes players wait longer between dodges.

---

## Reduce dodge spam

Increase:

```json
"cooldownTicks": 100
```

This produces approximately:

```text
5 seconds
```

between successful dodges.

This can reduce repeated Energy use over time, but it also makes dodge less available in combat.

---

## Shorter dodge

Decrease:

```json
"maxDistance": 2.0
```

---

## More precise collision detection

Decrease:

```json
"stepSize": 0.15
```

Do not reduce it below:

```text
0.05
```

because the config validator rejects smaller values.

---

# Current `debug` Setting

The config currently contains:

```json
"debug": false
```

However, the current sprint and dodge handlers do not read this value.

Changing it currently has no visible combat-debug effect in this build.

It is best left at:

```json
false
```

unless a future version connects it to diagnostic output.

---

# Default Configuration Summary

```json
{
  "enabled": true,
  "debug": false,
  "sprint": {
    "enabled": true,
    "drainIntervalTicks": 10,
    "energyPerInterval": 1,
    "minEnergyToSprint": 2,
    "stopSprintWhenEmpty": true
  },
  "dodge": {
    "enabled": true,
    "cooldownTicks": 60,
    "energyCost": 15,
    "maxDistance": 2.8,
    "stepSize": 0.25,
    "allowBackward": true,
    "allowSideways": true
  }
}
```

---

# Related Pages

- [[Energy & Stamina]]
- [[Energy & Stamina Config]]
- [[Configuration Guide]]
- [[Commands]]
