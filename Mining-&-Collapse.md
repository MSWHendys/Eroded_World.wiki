# Mining & Collapse

Mining is not only a source of resources.

Eroded World remembers how heavily an area has been excavated. Repeated mining in the same territory gradually makes underground work more dangerous and can eventually trigger a cave collapse.

The cave-collapse system is separate from the player's **Energy** system, although both systems react to mining.

---

# Territory Cells

Environmental territory is divided into cells.

Each cell covers:

```text
3 × 3 chunks
```

Mining anywhere inside the same cell contributes to the state of that entire cell.

This means repeatedly extending a mine within the same 3×3 chunk area continues to build local mining pressure even when the player moves between individual chunks.

---

# Mining Score

Cave collapses use a dedicated value called:

```text
miningScore
```

Every player-broken block in the territory cell increases this score.

Default cave-collapse threshold:

```text
250
```

Until the cell reaches the configured threshold, mining cannot trigger a cave collapse.

Default:

```json
"miningThreshold": 250
```

Once the threshold has been reached, subsequent block breaking underground can roll a collapse chance.

> [!IMPORTANT]
> `miningScore` is not the same value as the decaying mining pressure used by the Territory Threat system.

---

# Mining Score vs Mining Pressure

The territory system tracks two related mining values.

## `miningScore`

Used primarily for cave-collapse eligibility.

- increases as players break blocks,
- determines when collapses become possible,
- determines the collapse chance tier,
- currently does **not automatically decay**.

## Mining pressure

Used as part of the Territory Threat calculation.

Mining activity increases this pressure, and some blocks contribute additional values.

Examples include:

- ores,
- overworld base stone,
- Nether base stone.

This value gradually decays over time.

Because these are separate systems, leaving a mine alone can reduce its current Territory Threat, but it does not currently reset its accumulated cave-collapse `miningScore`.

---

# When can a collapse happen?

A cave collapse is checked after a player breaks a block.

With the default configuration, all of the following must be true:

1. the Territory system is enabled,
2. Cave Collapse is enabled,
3. the broken block is at **Y 50 or below**,
4. the territory cell has reached at least **250 miningScore**,
5. the collapse cooldown has expired,
6. the random collapse roll succeeds,
7. the collapse is not prevented by an overhead stabilizer or a held Warding Lamp.

Default values:

```json
"caveCollapseEnabled": true,
"miningThreshold": 250,
"collapseCooldownMs": 3000,
"collapseMaxY": 50
```

---

# Collapse Depth

The default maximum Y level is:

```text
Y 50
```

Blocks broken above this level do not trigger cave-collapse checks.

Blocks broken at:

```text
Y 50 or below
```

can trigger a collapse once the other requirements are satisfied.

This makes deep mining significantly more dangerous than surface construction.

---

# Collapse Chance

Reaching `miningThreshold` does not guarantee an immediate collapse.

Each eligible block break rolls a probability based on the accumulated `miningScore`.

Default tiers:

| Mining Score | Default chance |
|---|---:|
| `250–499` | **8%** |
| `500–999` | **18%** |
| `1000+` | **35%** |

Configuration:

```json
"collapseChanceLow": 0.08,
"collapseChanceMid": 0.18,
"collapseChanceHigh": 0.35
```

The score boundaries `500` and `1000` are currently part of the collapse logic.

`miningThreshold` determines when collapse checks begin.

For example, increasing:

```json
"miningThreshold": 600
```

means the first possible collapses already use the middle chance tier.

---

# Collapse Cooldown

After a collapse event is processed, the territory cell receives a cooldown.

Default:

```json
"collapseCooldownMs": 3000
```

This means:

```text
3000 ms = 3 seconds
```

During this period another collapse cannot trigger in the same territory cell.

A collapse prevented by a stabilizer or Warding Lamp also starts this cooldown.

---

# Collapse Direction

The current system tries to keep the collapse away from the block directly in front of the player.

The collapse direction depends on where the player is looking.

## Normal tunnel mining

When mining horizontally or upward, the cave-in forms **behind the player**.

The collapse begins approximately:

```text
3 blocks behind the player
```

and extends farther backward through the tunnel.

This is intentional.

The collapse should close part of the tunnel behind the miner rather than suddenly filling the area directly in front of them.

The direction is calculated from the player's actual horizontal look direction, so diagonal tunnels are handled correctly as well.

---

## Mining downward

When the player is looking clearly downward:

```text
pitch > 45°
```

the collapse is generated **above the player** instead.

This is designed for situations where the player is digging a shaft downward.

The collapse starts safely above the player's body rather than generating gravel from the block being mined below them.

---

# Collapsing Blocks

The cave-in primarily converts natural underground blocks into gravel.

Blocks currently treated as collapsible include:

- Stone
- Deepslate
- Tuff
- Andesite
- Diorite
- Granite

During a downward/overhead collapse, empty ceiling space may also receive falling gravel.

The system does not simply replace every block in the affected area.

Non-collapsible blocks are normally left untouched.

---

# Warning Effects

When an unprotected collapse triggers, the player receives environmental warning effects before or during the cave-in.

These include:

- Warden heartbeat sound,
- gravel breaking sound,
- falling gravel dust,
- additional collapse sound effects.

The intention is to make an unstable mine recognizable through both audio and visual feedback.

---

# Tunnel Stabilizers

Supported tunnels can prevent cave collapses.

The current stabilizer tag is:

```text
#eroded:stabilizers
```

By default, it contains:

```text
#minecraft:logs
```

This means ordinary Minecraft logs can be used as tunnel supports.

---

# Correct Stabilizer Placement

A stabilizer must actually be installed **overhead**.

The system checks a ceiling band:

```text
2–4 blocks above the player's feet
```

A log placed:

- on the floor,
- below the player,
- against a low wall outside the ceiling band

does **not** count as a valid tunnel stabilizer.

This prevents a random nearby log from protecting an entire mining area.

---

# Stabilizer Radius

Default horizontal protection radius:

```json
"stabilizerRadius": 8
```

The system searches horizontally around the player while still requiring the stabilizer to be in the overhead ceiling band.

The search uses a circular horizontal area rather than a full square.

> [!NOTE]
> Although configuration validation currently accepts values above `8`, the active collapse implementation limits the effective stabilizer radius to a maximum of:
>
> ```text
> 8 blocks
> ```
>
> Values higher than `8` therefore currently provide no additional protection.

---

# What happens when a stabilizer blocks a collapse?

The stabilizer is checked only after a collapse roll has succeeded.

If a valid overhead stabilizer is found:

- the physical cave-in is cancelled,
- a warning/support sound is played,
- no collapse mob is spawned,
- the territory collapse cooldown begins.

The stabilizer does not reduce `miningScore`.

It protects the tunnel from the collapse event itself.

---

# Warding Lamp Protection

A **Warding Lamp** can also stop a triggered cave collapse.

For cave-collapse protection, the player must be holding the Warding Lamp in either:

- main hand,
- off hand.

When it blocks a collapse:

- the cave-in is cancelled,
- special sound effects play,
- Soul and End Rod particles appear,
- the player receives collapse-blocked feedback,
- the territory collapse cooldown begins.

The Warding Lamp acts as an emergency personal countermeasure.

It does not reset the area's accumulated `miningScore`.

---

# Collapse Mobs

A successful physical collapse can also produce an additional hostile encounter.

Default chance:

```json
"collapseMobSpawnChance": 0.25
```

or:

```text
25%
```

Possible collapse mobs currently include:

- Zombie
- Skeleton
- Spider
- Creeper

The spawned mob is marked as an Eroded mutated/special mob.

The system attempts to place it safely **behind the collapsed area**, rather than immediately on top of the player.

A collapse prevented by a stabilizer or Warding Lamp does not reach this mob-spawning stage.

---

# Recommended Mining Strategy

For safer long-term mining:

- install log supports in the **ceiling**, not on the floor,
- place supports before a territory reaches heavy mining levels,
- spread very large mining operations across multiple territory cells,
- pay attention to collapse warning sounds,
- keep a Warding Lamp available as emergency protection,
- do not assume an old heavily mined cell becomes collapse-safe simply because it has been abandoned,
- remember that Energy exhaustion and cave instability are separate dangers.

---

# Important Defaults

| Setting | Default |
|---|---:|
| `caveCollapseEnabled` | `true` |
| `miningThreshold` | `250` |
| `collapseMaxY` | `50` |
| `collapseCooldownMs` | `3000` |
| `stabilizerRadius` | `8` |
| `collapseChanceLow` | `0.08` |
| `collapseChanceMid` | `0.18` |
| `collapseChanceHigh` | `0.35` |
| `collapseMobSpawnChance` | `0.25` |

These settings are located in:

```text
config/ErodedWorld/territory.json
```

For the complete configuration reference, see:

[[Territory & Ecosystem Config]]

For Energy consumed while mining, see:

[[Energy & Stamina]]

and:

[[Energy & Stamina Config]]