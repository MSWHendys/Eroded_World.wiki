# Commands

The main Eroded World command root is:

```mcfunction
/eroded
```

Commands are divided into:

- administrative commands,
- player HUD and audio settings,
- Territory Claim administration,
- Environmental Territory diagnostics.

---

# Administration

## `/eroded reload`

Reloads all Eroded World configuration files.

```mcfunction
/eroded reload
```

**Permission:** OP level 2

Use this command after manually editing configuration files.

The current configuration system validates the new configuration before activating it.

If a configuration file is invalid, the reload is rejected rather than activating invalid values.

See:

[[Configuration Guide]]

---

## `/eroded chest`

Gives the executing player an admin Eroded Loot Chest.

```mcfunction
/eroded chest
```

**Permission:** OP level 2

The received chest contains the internal Eroded Loot marker.

It can be used for:

- custom dungeons,
- events,
- admin-created loot locations,
- testing the Eroded Loot system.

The command must be executed by a player.

---

## `/eroded energy <player> <amount>`

Sets a player's Energy.

```mcfunction
/eroded energy <player> <amount>
```

**Permission:** OP level 2

Example:

```mcfunction
/eroded energy Steve 100
```

The minimum accepted command value is:

```text
0
```

Values above the configured maximum Energy are automatically clamped to the player's maximum Energy.

For the default configuration:

```text
Maximum Energy = 100
```

Setting Energy to:

```text
0
```

also triggers the normal Energy Collapse state.

See:

[[Energy & Stamina]]

---

# Player HUD

## `/eroded icon <position>`

Changes the player's Energy HUD position.

```mcfunction
/eroded icon <position>
```

**Permission:** Everyone

Available positions:

```text
left_down
right_down
center_down
left_up
right_up
center_up
```

Example:

```mcfunction
/eroded icon center_down
```

The HUD is briefly displayed after changing the position, even if Energy is currently full.

This allows the player to preview the selected location.

The setting is saved on the client.

---

# Darkness Heartbeat Settings

Players can individually adjust the heartbeat audio used by the Darkness system.

These commands do not require operator permission.

---

## `/eroded sound volume <1-10>`

Changes heartbeat volume.

```mcfunction
/eroded sound volume <1-10>
```

Example:

```mcfunction
/eroded sound volume 7
```

Accepted values:

```text
1–10
```

Internally this corresponds approximately to:

| Player value | Volume multiplier |
|---:|---:|
| `1` | `0.2×` |
| `10` | `1.0×` |

Intermediate values are scaled between these limits.

---

## `/eroded sound delay <1-10>`

Changes the heartbeat delay.

```mcfunction
/eroded sound delay <1-10>
```

Accepted values:

```text
1–10
```

Internally:

| Player value | Delay multiplier |
|---:|---:|
| `1` | `0.5×` |
| `10` | `2.0×` |

A lower delay results in faster heartbeat timing.

A higher delay creates a longer pause between heartbeat events.

---

## `/eroded sound info`

Displays heartbeat tuning information.

```mcfunction
/eroded sound info
```

---

## `/eroded sound reset`

Resets heartbeat tuning to:

```text
Volume: 1.0×
Delay:  1.0×
```

Command:

```mcfunction
/eroded sound reset
```

---

## Sound command cooldown

Heartbeat tuning commands share a short anti-spam cooldown.

Current cooldown:

```text
1 second
```

The changed volume and delay values are saved to the client's Darkness configuration.

---

# Territory Administration

All commands below:

```mcfunction
/eroded territory ...
```

require:

```text
OP level 2
```

They operate in the **current dimension/world**.

---

# Player Territory Claims

## `/eroded territory info`

Displays information about the Territory Claim at the executing player's current position.

```mcfunction
/eroded territory info
```

The command can locate a claim when the player is:

- standing on its Territory Anchor,
- inside an active claim,
- inside a pending claim.

Displayed information includes:

- owner name,
- owner UUID,
- Anchor coordinates,
- claim radius,
- total protected area size,
- active state.

Example for the default radius:

```text
Radius: 10
Area: 21 × 21
```

---

## `/eroded territory list`

Lists all stored player Territory Claims in the current world.

```mcfunction
/eroded territory list
```

The list includes information such as:

- claim number,
- owner,
- Anchor coordinates,
- radius,
- active state.

Both active and currently stored non-active claims can appear.

---

# Removing Claims

## `/eroded territory remove`

Removes the Territory Claim at the executing player's current position.

```mcfunction
/eroded territory remove
```

The command removes:

- the stored claim,
- its Territory Anchor block.

This is an administrative removal and does not behave like the owner's normal Survival-mode Anchor removal.

---

## `/eroded territory remove <x> <y> <z>`

Removes a Territory Claim at a selected position.

```mcfunction
/eroded territory remove <x> <y> <z>
```

Example:

```mcfunction
/eroded territory remove 120 64 -350
```

Minecraft relative coordinates are also supported:

```mcfunction
/eroded territory remove ~ ~ ~
```

The selected position can be:

- the Anchor position,
- a position inside the claim.

If a matching claim is found, both the claim and its Anchor block are removed.

---

# Connected Claims

## `/eroded territory connected`

Analyzes Territory Claims connected to the claim at the player's current position.

```mcfunction
/eroded territory connected
```

This command is useful for diagnosing multi-Anchor territories.

It reports:

- the owner of the selected claim,
- number of connected claims,
- total number of active claims belonging to that owner,
- which of the owner's Anchors belong to the connected group.

The command must be executed by a player standing inside or at a Territory Claim.

See:

[[Territory System]]

---

# Environmental Territory Diagnostics

The following commands inspect the **environmental 3×3 chunk Territory Cell system**.

They are different from Player Territory Claims.

---

## `/eroded territory cell`

Displays environmental information about the Territory Cell containing the player.

```mcfunction
/eroded territory cell
```

The command reports:

- Territory Cell coordinates,
- `miningScore`,
- current mining pressure,
- pollution,
- forestation,
- time since the last player-driven activity,
- time since the last cave collapse.

This is one of the most useful commands for testing:

- cave collapses,
- Territory Threat,
- environmental decay,
- ecosystem behavior.

The command must be executed by a player.

---

## `/eroded territory cells`

Displays how many environmental Territory Cells are currently stored in the world state.

```mcfunction
/eroded territory cells
```

This is useful when testing:

- Territory State persistence,
- State Pruning,
- long-running servers,
- environmental activity.

---

# Clear All Claims

## `/eroded territory clear`

Removes **all Player Territory Claims** in the current world.

```mcfunction
/eroded territory clear
```

For every stored claim, the command removes:

- the claim data,
- the Territory Anchor block.

> [!WARNING]
> This is a destructive administration command.
>
> It affects every stored Player Territory Claim in the current world.

It does **not** clear Environmental Territory Cells.

For environmental cell count, use:

```mcfunction
/eroded territory cells
```

---

# Command Summary

## Player Commands

| Command | Purpose |
|---|---|
| `/eroded icon <position>` | Change Energy HUD position |
| `/eroded sound volume <1-10>` | Change heartbeat volume |
| `/eroded sound delay <1-10>` | Change heartbeat timing |
| `/eroded sound info` | Display heartbeat tuning |
| `/eroded sound reset` | Reset heartbeat tuning |

---

## Administrator Commands

| Command | Purpose |
|---|---|
| `/eroded reload` | Reload configuration |
| `/eroded chest` | Give admin Eroded Loot Chest |
| `/eroded energy <player> <amount>` | Set player Energy |
| `/eroded territory info` | Inspect claim at current position |
| `/eroded territory list` | List Player Territory Claims |
| `/eroded territory remove` | Remove claim at current position |
| `/eroded territory remove <pos>` | Remove selected claim |
| `/eroded territory connected` | Diagnose connected claims |
| `/eroded territory cell` | Inspect environmental Territory Cell |
| `/eroded territory cells` | Count stored environmental cells |
| `/eroded territory clear` | Remove all Player Territory Claims |

---

# Debug Keybind

Default Eroded Debug key:

```text
F6
```

The keybind can be changed in Minecraft Controls.

In the current build, F6 toggles the:

```text
Territory Debug Overlay
```

The overlay displays information including:

### Territory

- `miningScore`
- mining
- pollution
- forestation
- Threat

### Energy

- current Energy,
- maximum Energy,
- current Energy state.

### CG

- Woodworking CG,
- Smelting CG,
- average CG.

### Crafting Quality

- Poor → Standard threshold,
- Standard → Excellent threshold,
- predicted crafting quality.

> [!IMPORTANT]
> The current Territory Debug Overlay is implemented for the integrated **singleplayer server**.
>
> It does not currently render this server-state information while connected to a dedicated multiplayer server.

---

# Related Pages

- [[Territory System]]
- [[Territory & Ecosystem Config]]
- [[Energy & Stamina]]
- [[Darkness & Atmosphere]]
- [[Configuration Guide]]