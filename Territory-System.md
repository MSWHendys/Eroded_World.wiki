# Territory System

The Territory System is the memory of the world. It tracks how players affect local areas and feeds that data into threat, ecosystem and mob behavior.

---

## Territory cells

The system works on larger territory cells based around 3×3 chunk areas. Each cell can track values such as:

- mining pressure,
- pollution,
- forest / ecosystem condition,
- resolved threat.

---

## Threat calculation

Default weights:

| Factor | Default weight |
|---|---:|
| Mining | 0.40 |
| Pollution | 0.50 |
| Forest pressure | 0.40 |

Threat is used by several systems, including mutated mobs, ecosystem decay and collapse danger.

---

## Ecosystem decay and recovery

When threat rises, grass can degrade and leaves can be affected. If an area calms down, grass can regrow depending on configuration.

Important defaults:

- `ecosystemDegradeThreatThreshold`: `0.60`
- `ecosystemRegenThreatThreshold`: `0.30`
- `ecosystemIntervalTicks`: `100`
- `ecosystemCalmDownDelay`: `1200`

---

## Mutated mobs

In high-threat areas, mobs can receive titles and stronger behavior. Default title tiers are:

- `Forsaken`
- `Eroded`
- `Apocalypse`

The system can also limit mobs per chunk and spawn mobs near players based on configured distance and intervals.

---

## Spawn protection

Spawn protection can prevent block breaking, block placing, explosions and piston movement inside the configured radius. Hostile mob spawning can also be controlled around protected spawn.

Default radius:

```json
"spawnProtectionRadius": 64
```

See [Territory & Ecosystem Config](Territory-&-Ecosystem-Config).
