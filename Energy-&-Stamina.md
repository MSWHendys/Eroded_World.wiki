# Energy & Stamina

Energy is the main physical resource that limits how much demanding activity a player can perform.

It affects movement, combat actions, mining, crafting and recovery. The system is server-authoritative: the client displays synchronized information, but the server decides Energy consumption, recovery and restrictions.

---

## What consumes Energy

Depending on configuration and enabled systems, Energy can be consumed by:

- sprinting,
- dodging,
- mining,
- crafting,
- anvil and smithing actions,
- other Energy-integrated survival actions.

Different actions use Energy in different ways.

For example, sprinting drains Energy continuously, dodging has a fixed cost, while mining accumulates work and consumes Energy according to the type of block and tool being used.

---

## Energy states

With the default configuration, the maximum Energy is:

```text
100
```

The current Energy percentage determines the player's state:

| State | Default range | Meaning |
|---|---:|---|
| **Normal** | 51–100% | Normal performance. |
| **Tired** | 21–50% | Warning state. Mining speed is reduced. |
| **Exhausted** | 1–20% | Critical Energy level. Mining becomes very slow and demanding actions become difficult to maintain. |
| **Empty** | 0% | The player enters Energy Collapse. |

Default thresholds in `energy.json`:

```json
"thresholds": {
  "emptyPercent": 0,
  "exhaustedPercent": 20,
  "tiredPercent": 50
}
```

---

## Mining and Energy

Mining Energy is deterministic.

The old probability-based mining Energy system has been replaced by a work-based system. Breaking blocks now accumulates mining work until enough work has been performed to consume Energy.

Blocks are divided into two main categories:

### Hard blocks

Hard blocks include substantial work such as:

- stone,
- ores,
- deepslate,
- metal blocks,
- logs,
- planks,
- other blocks normally associated with pickaxes or axes.

With a suitable fast tool, the default cost is approximately:

```text
1 Energy per 4 blocks
```

Using a slow or unsuitable tool increases the Energy cost.

### Soft blocks

Soft blocks include:

- dirt,
- sand,
- gravel,
- clay,
- snow,
- leaves,
- wool,
- glass,
- many decorative blocks,
- shovel and hoe related blocks,
- ordinary natural hand-work.

With an appropriate tool or normal hand-work, the default cost is approximately:

```text
1 Energy per 10 blocks
```

Using an unsuitable tool can significantly increase the cost.

---

## Tool efficiency matters

Mining Energy depends not only on the block, but also on how suitable the held tool is.

The mining system distinguishes between:

- **Fast** — correct and efficient tool,
- **Slow** — suitable but inefficient tool,
- **Wrong** — unsuitable tool,
- **Natural hand-work** — blocks intended to be reasonably worked without a specialized tool.

Using the wrong tool on hard blocks is intentionally expensive.

This means digging stone by hand can consume much more Energy than mining the same stone with a suitable pickaxe.

---

## Mining speed and low Energy

Energy also directly affects block-breaking speed.

Default mining speed scaling:

| Energy | Mining speed |
|---|---:|
| **51–100%** | 100% |
| **21–50%** | 50% |
| **1–20%** | 10% |
| **0%** | 10% by default |

The default configuration allows mining at zero Energy:

```json
"allowMiningAtZero": true
```

This means reaching zero Energy does not permanently prevent the player from breaking blocks.

However, mining remains extremely slow and reaching zero also triggers Energy Collapse.

Passive Energy regeneration is normally paused while the player is actively mining. This prevents slow mining from regenerating more Energy than the mining itself consumes.

---

## Energy Collapse

When Energy reaches exactly `0`, the player enters a temporary Energy Collapse.

Default collapse duration:

```text
5 seconds
```

During the collapse:

- sprinting is forcibly stopped,
- movement speed is reduced,
- Energy remains at zero,
- normal passive recovery does not occur until the collapse ends.

Default movement multiplier:

```text
50%
```

After the collapse expires, the player automatically recovers to:

```text
1 Energy
```

and normal Energy regeneration can continue.

Energy Collapse is separate from the cave-collapse system.

---

## Sprinting

Sprinting consumes Energy continuously.

With the default combat configuration:

```text
1 Energy every 10 ticks
```

The player must normally have at least:

```text
2 Energy
```

to continue sprinting.

When Energy becomes too low, sprinting is stopped.

Sprint settings are configured in `combat.json`.

See [[Combat & Movement Config]].

---

## Dodging

Dodging also consumes Energy.

Default dodge cost:

```text
15 Energy
```

If the player cannot afford the Energy cost, the dodge does not occur.

Dodge cost, cooldown and movement distance are configured separately in `combat.json`.

---

## Recovery

Energy can recover in several ways.

### Passive regeneration

Passive regeneration is enabled by default.

Default regeneration:

```text
+1 Energy every 15 seconds
```

Passive regeneration continues until maximum Energy is reached.

Active mining can pause the passive regeneration timer.

### Sleep

Sleeping restores Energy completely by default.

```json
"sleepRestoresFull": true
```

### Food

Eating food can restore additional Energy.

Food is evaluated by category, including:

- fruit,
- vegetables,
- grain,
- meat,
- fish,
- meals,
- special foods.

Raw, cooked and processed foods can use different multipliers.

Dangerous or poisonous food can instead reduce Energy and cause negative effects.

The exact values can be changed in `energy.json`.

---

## Energy Drink

The **Energy Drink** is a special recovery item.

```text
eroded:energy_drink
```

When consumed, it restores Energy directly to:

```text
100%
```

The Energy Drink cannot be consumed while Energy is already full.

It is intended as a powerful emergency recovery item.

---

## Energy Stabilizer

The **Energy Stabilizer** uses the internal item ID:

```text
eroded:adrenaline_shot
```

When consumed, it temporarily prevents Energy consumption.

Default immunity duration:

```text
120 seconds
```

During this immunity window, Energy-consuming actions normally do not reduce the player's Energy.

The Stabilizer does not permanently disable the Energy system and does not replace normal recovery.

It is designed as an emergency survival item.

---

## HUD

The Energy HUD displays the player's synchronized Energy status.

By default, the HUD is hidden while Energy is completely full and appears when Energy starts decreasing.

The HUD also changes its visual state as Energy falls.

Default HUD thresholds include:

```text
Green:  51%+
Yellow: 35%+
Orange: 25%+
Blink:  below 20%
```

The HUD position can be changed with:

```text
/eroded icon <position>
```

Available positions:

```text
left_down
right_down
center_down
left_up
right_up
center_up
```

Changing the HUD position briefly displays the Energy indicator so the new position can be previewed.

---

## Configuration

Most Energy behavior is configured in:

```text
config/ErodedWorld/energy.json
```

Movement-related Energy settings such as sprinting and dodging are configured in:

```text
config/ErodedWorld/combat.json
```

For a complete list of Energy configuration options, see:

[[Energy & Stamina Config]]

For sprint and dodge configuration, see:

[[Combat & Movement Config]]