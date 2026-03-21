# ❓ Frequently Asked Questions (FAQ)

Everything you need to know about surviving in the Eroded World.

---

### 🟢 General Questions

#### What is the goal of Eroded World?
Eroded World is a hardcore survival overhaul. The goal is to make the environment a persistent threat. Instead of just gathering resources, you must manage your energy, protect your mining sites from collapsing, and survive a darkness that actively tries to kill you.

#### Is this mod compatible with other biomes or cave mods?
Yes! Since the mod uses the standard Minecraft `PersistentState` and heightmaps, it should be compatible with most world-generation mods like Terralith or Tectonic.

#### Can I use this on a server?
Absolutely. The mod is split into Server and Client components. Most calculations (Energy, Territory, Collapses) are handled by the server to ensure a synchronized and fair experience for all players.

---

### ⚡ Energy & Stamina

#### Why can't I sprint or mine blocks?
You are likely **Exhausted** or **Empty**. Check your Energy HUD. If your energy reaches zero, your body collapses. You need to eat food or sleep to restore your energy levels.

#### Does all food restore the same amount of energy?
No. High-tier foods (like Golden Apples or Farmer’s Delight stews) restore significantly more energy than basic snacks like dried kelp or raw vegetables.

---

### ⛏ Mining & Collapses

#### My tunnel just collapsed! How do I prevent this?
Caves become unstable when the `miningScore` of the area is too high. To prevent collapses, place **Logs** or blocks tagged as `eroded:stabilizers` to support the ceiling.

#### Can collapses kill me?
Yes. Falling gravel and stone deal significant damage. Additionally, collapses can trigger the spawning of "Eroded" monsters buried deep within the earth.

---

### 🛠 Crafting & Quality

#### Why is my sword "POOR" quality?
Crafting quality is determined by your current **Energy Level** and your **Skill Progress**. If you craft while exhausted, you are much more likely to produce a Poor item with reduced durability.

#### Can I upgrade a POOR item to EXCELLENT?
Not directly. Once an item is crafted, its quality is set. However, using an anvil to repair items will eventually lower their quality over time. It is always better to craft a new item when you are well-rested.

---

### 🌘 Darkness & Mobs

#### Why did my torches just go out?
You probably encountered a **Light Eater**. These are mutated versions of mobs that spawn in high-threat areas. They will actively extinguish your light sources to make you vulnerable.

#### Why can't I see anything even with my brightness at 100%?
Eroded World implements a **True Darkness** system. It bypasses standard gamma settings to ensure that darkness remains a gameplay mechanic, not just a cosmetic effect. You **must** use light sources to navigate.

---

### 🛡 Protection & Safety

#### Can other players steal from my Death Chest?
Your items are protected by a magical seal for a specific amount of time (configurable by the server). During this period, only you can open your remains. Once the timer expires, the chest becomes accessible to anyone.

#### Why can't I place blocks near the Spawn?
The **Spawn Sovereignty** system protects the starting area from griefing and monsters. In this zone, block placement, breaking, and explosions are disabled for non-admin players.