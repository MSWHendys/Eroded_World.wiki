# Mining & Collapse

Mining is dangerous because the world tracks underground pressure. The more players mine in the same territory, the more unstable it can become.

---

## Instability

Mining contributes to local `miningScore`. When the score exceeds configured limits and other conditions are met, the area can trigger a cave collapse.

Important defaults:

- `miningThreshold`: `150`
- `collapseMaxY`: `50`
- `collapseCooldownMs`: `3000`
- `stabilizerRadius`: `4`

---

## Collapse chance

The default collapse chances are tiered:

| Threat range | Default chance |
|---|---:|
| Low | 0.08 |
| Mid | 0.18 |
| High | 0.35 |

A collapse can also spawn hostile mobs using `collapseMobSpawnChance`.

---

## Stabilizers

Supported tunnels are safer. Stabilizer logic checks nearby stabilizer blocks within the configured radius. Logs and tagged stabilizer blocks are intended as tunnel supports.

Basic mining advice:

- do not remove every support block,
- place supports before long mining sessions,
- leave dangerous areas to calm down,
- avoid repeated mining in the same 3×3 chunk cell.

---

## Warding Lamp interaction

The lamp can help hold back a collapse according to the current gameplay logic and localization. It should be treated as an emergency countermeasure, not as a replacement for proper support.

See [Territory & Ecosystem Config](Territory-&-Ecosystem-Config).
