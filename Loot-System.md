# Loot System

The Eroded Loot system makes exploration containers more meaningful.

---

## Eroded loot chests

A chest can become an Eroded Loot chest. These chests can be protected and filled by the mod's custom loot rules.

Default chance for generated Eroded Loot:

```json
"erodedLootChance": 0.5
```

Default maximum items per chest:

```json
"maxItemsPerChest": 5
```

---

## Admin loot chest

Operators can create a pre-tagged loot chest with:

```mcfunction
/eroded chest
```

This gives a normal chest item with custom Eroded loot data attached. When used in custom structures or events, it can serve as a controlled reward container.

---

## Default loot categories

The default loot pool includes:

- food,
- torches and lanterns,
- sticks, leather, string, bones and coal,
- wood planks,
- wooden, stone and iron tools,
- bows, crossbows and arrows,
- leather and iron armor,
- ores and valuables,
- redstone-related materials,
- utility items,
- rare items such as enchanted books, name tags and saddles,
- special keys such as `minecraft:trial_key`.

See [Loot System Config](Loot-System-Config).
