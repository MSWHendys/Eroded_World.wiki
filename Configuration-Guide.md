# Configuration Guide

Eroded World uses its own **native JSON configuration system**.

It does **not** require Cloth Config API or AutoConfig for configuration handling.

All Eroded World configuration files are stored under:

```text
config/ErodedWorld/
```

Each major gameplay system has its own JSON file.

---

# Config Files

| File | Wiki page | Purpose |
|---|---|---|
| `energy.json` | [[Energy & Stamina Config]] | Energy, mining Energy, regeneration, food recovery, Energy Collapse and HUD settings |
| `crafting.json` | [[Crafting & Quality Config]] | Crafting Energy costs, CG progression and item Quality |
| `darkness.json` | [[Darkness & Atmosphere Config]] | Darkness, heartbeat, Light Eaters, Eroded Torch and Warding Lamp |
| `territory.json` | [[Territory & Ecosystem Config]] | Environmental Territory, Cave Collapse, ecosystem, Eroded mobs, Player Claims and Spawn Protection |
| `death.json` | [[Death & Soul Recovery Config]] | Death Chest, Return Compass, hologram, protection and Respawn Protection |
| `combat.json` | [[Combat & Movement Config]] | Dodge and sprint Energy settings |
| `loot.json` | [[Loot System Config]] | Eroded Loot generation, loot pool and container behavior |

---

# First Start

When Eroded World starts for the first time, missing configuration files are automatically created from validated default values.

For example:

```text
config/
└── ErodedWorld/
    ├── combat.json
    ├── crafting.json
    ├── darkness.json
    ├── death.json
    ├── energy.json
    ├── loot.json
    └── territory.json
```

You normally do not need to create these files manually.

---

# Editing Configuration

Configuration files are normal UTF-8 JSON files.

A basic JSON object looks like:

```json
{
  "enabled": true,
  "exampleValue": 10
}
```

JSON syntax is strict.

Use:

- double quotes around object keys and text values
- `true` or `false` for booleans
- `.` as the decimal separator
- commas between entries
- valid JSON numbers

Do not use JavaScript-style comments or trailing commas.

---

# Strict JSON Validation

Eroded World validates the raw JSON syntax **before** the configuration is deserialized.

This prevents malformed values from being silently accepted.

For example, these values are invalid:

```json
{
  "enabled": tru
}
```

```json
{
  "enabled": fajse
}
```

```json
{
  "enabled": TRUE
}
```

Valid JSON booleans are only:

```json
true
false
```

The literal:

```json
null
```

is also valid JSON where the configuration structure allows it.

The validator also rejects problems such as:

- missing quotation marks
- malformed numbers
- trailing commas
- unfinished strings
- invalid escape sequences
- unexpected data after the JSON value
- invalid boolean or null literals

When possible, syntax errors include the line and column where the problem was detected.

---

# Semantic Validation

Valid JSON syntax does not automatically mean valid Eroded World configuration.

After parsing, every config also performs semantic validation.

Examples include checks such as:

- percentages must remain between `0` and `100`
- probabilities must remain between `0.0` and `1.0`
- counts cannot be negative where negative values make no sense
- minimum and maximum values must remain in the correct order
- related thresholds must remain logically ordered
- required strings cannot be empty

Example:

```json
{
  "erodedLootChance": 5.0
}
```

is valid JSON syntax, but invalid Eroded World configuration because a probability cannot exceed `1.0`.

Such values are rejected during loading or reload.

---

# Reloading Configuration

After editing the JSON files, reload Eroded World with:

```mcfunction
/eroded reload
```

Permission required:

```text
OP level 2
```

A successful reload applies the new configuration without requiring a server restart.

---

# Transactional Reload

A normal runtime reload is **transactional**.

All seven Eroded World configuration files are checked as one configuration set.

If every file is valid:

1. all new values are accepted
2. missing configuration options are migrated
3. the new configuration becomes active
4. `.last-good` snapshots are updated

If **any one file is invalid**:

1. the invalid file is backed up
2. the invalid file is restored to a valid version
3. the reload reports failure
4. valid edits made to the other configuration files are **not activated during that reload**
5. those unaffected systems keep their previously active runtime values

This prevents a partially applied configuration state.

### Example

Suppose you edit:

```text
energy.json
loot.json
territory.json
```

and `loot.json` contains invalid JSON.

Running:

```mcfunction
/eroded reload
```

will reject the configuration transaction.

The invalid `loot.json` is recovered, but the new edits in `energy.json` and `territory.json` are not activated yet.

After fixing or confirming the restored file, run:

```mcfunction
/eroded reload
```

again.

If all seven files are now valid, the complete set is activated.

---

# `.last-good` Backup

Eroded World keeps validated recovery snapshots under:

```text
config/ErodedWorld/.last-good/
```

Example:

```text
config/
└── ErodedWorld/
    ├── .last-good/
    │   ├── combat.json
    │   ├── crafting.json
    │   ├── darkness.json
    │   ├── death.json
    │   ├── energy.json
    │   ├── loot.json
    │   └── territory.json
    └── ...
```

A `.last-good` snapshot is updated only after the active file passes strict syntax and semantic validation.

An invalid config is never intentionally promoted to the recovery snapshot.

---

# Invalid Config Backups

When a configuration file is invalid, Eroded World preserves the malformed administrator file before replacing it.

Invalid files are stored under:

```text
config/ErodedWorld/.invalid/
```

Each failure receives a timestamped incident directory.

Example:

```text
config/
└── ErodedWorld/
    └── .invalid/
        └── 20260907-220500-123/
            └── loot.json
```

This allows the administrator to inspect what was wrong without losing the edited file.

The timestamp is generated automatically and will differ for every incident.

---

# Recovery Process

When a config fails validation, Eroded World attempts recovery in this order.

## 1. Preserve the invalid file

The malformed file is copied into:

```text
.invalid/<timestamp>/
```

before the original is replaced.

If Eroded World cannot create this diagnostic backup, it does **not** intentionally overwrite the malformed file.

The currently valid runtime configuration is used as the fallback where possible.

---

## 2. Restore `.last-good`

If a valid snapshot exists under:

```text
.last-good/
```

the active config file is restored from that snapshot.

The snapshot itself is strictly revalidated before use.

---

## 3. Runtime fallback

If no usable `.last-good` snapshot exists during a running server session, Eroded World falls back to the already active validated runtime configuration.

---

## 4. Default fallback

During first startup, when no previous valid runtime configuration is available, Eroded World can recover using validated defaults.

---

# Invalid `.last-good` Snapshot

A `.last-good` file is not blindly trusted.

If a recovery snapshot itself is invalid:

1. it is rejected
2. it is preserved in the current `.invalid` incident directory
3. Eroded World falls back to the current validated runtime configuration or validated defaults

The invalid snapshot can appear with a name similar to:

```text
last-good-energy.json
```

inside the incident directory.

---

# Automatic Config Migration

Eroded World automatically adds **new missing configuration keys** introduced by later mod versions.

For example, suppose an older `energy.json` contains:

```json
{
  "server": {
    "enabled": true
  }
}
```

and a newer Eroded World version introduces additional settings under `server`.

During a successful load, missing options are merged from the current defaults and written to the existing configuration.

Existing administrator values are preserved.

The migration is **additive**:

- missing keys are added
- existing values are kept
- unknown legacy keys are not automatically deleted
- the entire config is not reset to defaults

This makes updating Eroded World safer on existing servers.

---

# Nested Settings

Missing settings are merged recursively.

For example, if an existing configuration already contains:

```json
{
  "server": {
    "mining": {
      "enabled": false
    }
  }
}
```

and a new version adds another key to the same `mining` object, the existing:

```json
"enabled": false
```

value is preserved while only the missing setting is added.

---

# Loot Migration

`loot.json` has an additional migration step.

Eroded World checks for required default Eroded World loot entries.

If a required mod item is missing, it can be appended automatically.

Current required Eroded entries include:

```text
eroded:territory_module
eroded:territory_anchor
eroded:energy_drink
eroded:adrenaline_shot
eroded:eroded_lamp
eroded:eroded_torch
```

If an entry with the same item ID already exists, its existing administrator-defined values are preserved.

See:

[[Loot System Config]]

---

# Atomic Writes

When Eroded World writes a configuration file, it first writes the new JSON to a temporary file.

The temporary file is then moved into place.

Where supported by the operating system, the replacement uses an atomic move.

This reduces the risk of leaving a partially written configuration file if a write is interrupted.

---

# Configuration Saved by the Mod

Some player-facing settings can also cause Eroded World to save parts of the active configuration.

When the mod saves these files, it validates the data before writing and attempts to preserve unknown existing JSON keys.

This is especially relevant to settings stored in:

```text
energy.json
darkness.json
```

---

# What Happens After an Update?

When updating to a newer Eroded World version:

1. keep your existing `config/ErodedWorld/` directory
2. start the updated mod or run `/eroded reload`
3. Eroded World validates the existing files
4. new missing options are merged from the current defaults
5. existing configured values remain unchanged
6. successful configs are saved and new `.last-good` snapshots are created

You normally do **not** need to delete old configs just because a new option was introduced.

> [!IMPORTANT]
> If the meaning or valid range of an existing option changes between releases, an old value can still fail semantic validation.
>
> In that case Eroded World will use the normal invalid-config recovery process.

---

# Recommended Editing Workflow

For a production server:

1. Keep the server's existing config files.
2. Edit only the values you want to change.
3. Make a manual backup before large changes.
4. Save the files as valid JSON.
5. Run:

```mcfunction
/eroded reload
```

6. Check the command result.
7. Check the server log if the reload failed.
8. Test the changed mechanic in-game.
9. Change one system at a time when tuning complex gameplay.

---

# If Reload Fails

If `/eroded reload` reports an invalid configuration:

1. check the server console/log
2. identify the reported config file
3. inspect:

```text
config/ErodedWorld/.invalid/
```

4. compare the invalid backup with the restored active file
5. correct the desired values
6. run `/eroded reload` again

Do not assume changes in unrelated config files were activated when the same reload contained an invalid file.

---

# Example Directory

A server that has already experienced one invalid configuration may look like:

```text
config/
└── ErodedWorld/
    ├── .invalid/
    │   └── 20260907-220500-123/
    │       └── loot.json
    ├── .last-good/
    │   ├── combat.json
    │   ├── crafting.json
    │   ├── darkness.json
    │   ├── death.json
    │   ├── energy.json
    │   ├── loot.json
    │   └── territory.json
    ├── combat.json
    ├── crafting.json
    ├── darkness.json
    ├── death.json
    ├── energy.json
    ├── loot.json
    └── territory.json
```

---

# Important Notes

- Eroded World uses native JSON configuration handling.
- Cloth Config API is not required for these configs.
- Configuration syntax is validated strictly.
- Configuration values are validated semantically.
- Runtime reload is transactional.
- Invalid edited files are preserved under `.invalid`.
- Valid recovery snapshots are stored under `.last-good`.
- New missing config keys are added automatically.
- Existing administrator values are preserved during additive migration.
- Missing config files are recreated from validated defaults.

---

# Related Pages

- [[Energy & Stamina Config]]
- [[Crafting & Quality Config]]
- [[Darkness & Atmosphere Config]]
- [[Territory & Ecosystem Config]]
- [[Death & Soul Recovery Config]]
- [[Combat & Movement Config]]
- [[Loot System Config]]
- [[Commands]]
