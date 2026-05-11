# Commands

The main command root is:

```mcfunction
/eroded
```

---

## Administration

### `/eroded reload`

Reloads Eroded World configuration and systems.

- Permission: OP level 2
- Use after manually editing generated config files.

### `/eroded chest`

Gives the executing operator a pre-tagged Eroded Loot chest.

- Permission: OP level 2
- Useful for custom dungeons, events and admin-placed rewards.

### `/eroded energy <player> <amount>`

Sets a player's energy to a specific value and immediately synchronizes it to the client.

- Permission: OP level 2
- Amount minimum: `0`

Example:

```mcfunction
/eroded energy Steve 100
```

---

## Player UI

### `/eroded icon <position>`

Changes the Energy HUD position.

Available positions:

- `left_down`
- `right_down`
- `center_down`
- `left_up`
- `right_up`
- `center_up`

---

## Darkness heartbeat tuning

### `/eroded sound volume <1-10>`

Changes heartbeat volume.

### `/eroded sound delay <1-10>`

Changes heartbeat delay/frequency.

### `/eroded sound info`

Shows current heartbeat tuning.

### `/eroded sound reset`

Resets heartbeat tuning to default values.

A short cooldown prevents players from spam-changing these values.

---

## Debug keybind

The client registers an Eroded debug keybind. By default the wiki uses **F6**, but players can change keybinds in Minecraft controls.

Debug overlays can show darkness and territory information useful for testing.
