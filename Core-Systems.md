# 🧠 Core Systems

Eroded World is built on multiple interconnected systems where every decision has a consequence. Your survival depends on how well you manage your resources and the environment.

---

## ⚡ Energy & Stamina
Energy is your primary resource for physical actions. It is managed by a server-authoritative system to ensure balanced gameplay.

- **Actions:** Sprinting, combat (dodging), mining, and even crafting consume energy.
- **States:**
    - **Normal:** Full performance.
    - **Tired:** Energy is low; regeneration starts to slow down.
    - **Exhausted:** You receive **Mining Fatigue** and can no longer sprint.
    - **Empty:** Your body collapses. You must wait for recovery or eat food.
- **Recovery:** Regenerate energy by sleeping or consuming high-quality food.

---

## 🌑 True Darkness
Darkness in Eroded World is not just a lack of light; it is a physical barrier and a source of danger.

- **Zero Visibility:** Deep caves and moonless nights are nearly pitch black. Raising your brightness settings will not bypass this.
- **Environmental Tension:** In complete darkness, you may hear a "heartbeat" effect, signaling that you are in a danger zone.
- **Light is Life:** Always carry torches, lanterns, or flares. Exploring without a light source is almost certain suicide.

---

## ⛏️ Mining & Structural Collapse
The earth is unstable. Aggressive mining without proper support will lead to environmental disasters.

- **Instability:** Each block mined increases the local `miningScore`. High scores below **Y=50** trigger cave-ins.
- **Collapse Warning:** Listen for creaking sounds and watch for falling dust—these are your last warnings to get out!
- **Structural Support:** Use **Wood Logs** or blocks tagged as **Stabilizers** to reinforce your tunnels. Supported areas are immune to collapses.
- **Hidden Threats:** Collapses can unearth buried "Eroded" monsters that have been trapped for centuries.

---

## 🌍 Territory & Threat Level
The world tracks player activity at a 3x3 chunk resolution, creating a dynamic difficulty map.

- **Threat Scaling:** Mining and pollution (from furnaces/machinery) increase the local Threat level.
- **Ecosystem Decay:** High threat causes grass to die and leaves to wither.
- **Mutated Mobs:** In high-threat areas, standard mobs are replaced by **Mutated Variants** (Forsaken, Eroded, Apocalypse) with higher health and resistance.
- **Light Eaters:** Beware! Mutated mobs can actively extinguish your torches and lanterns.

---

## 📦 Intelligent Loot System
The way you interact with containers has been completely redefined to encourage exploration over "looting and scooting."

- **Dynamic Eroded Loot:** Naturally generated chests have a **50% chance** to contain Eroded Loot. 
- **Magical Lock:** If a chest has Eroded Loot, it becomes **indestructible** and locked until searched.
- **Exploration Reward:** If a chest is NOT an Eroded chest, its protection vanishes after you search it, allowing you to mine and move the container.
- **Curated Gear:** Looted tools and armor often come with pre-defined **Quality Tiers**, giving you an immediate advantage or a desperate disadvantage.

---

## 🧭 Death & Soul Recovery
Death is punishing but fair. Your items are not simply deleted; they are anchored to the world.

- **Death Chests:** Upon death, your inventory is stored in a **Death Ender Chest** at your coordinates.
- **Magical Seal:** Your remains are protected by a timer. Other players cannot access your chest until the protection expires.
- **Return Compass:** You respawn with a soul-bound compass. It points to your remains across dimensions and even guides you through portals.
- **Resurrection Trauma:** After respawning, your energy is depleted. You must recover before heading back into the fray.

---
<p align="center">
  <em>"The world is not your enemy, but it is no longer your friend."</em>
</p>