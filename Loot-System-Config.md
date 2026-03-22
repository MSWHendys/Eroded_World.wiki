# 📦 Loot System Config (`loot.json`)

The Loot System redefines how players find resources in the world. Instead of standard vanilla chests, this system introduces **Eroded Chests** which are often magically protected and contain scaling rewards.

---

## 💻 Technical Implementation
For developers, here is the structure of the `LootConfig` class used to generate custom treasure tables.

<details>
<summary>🔎 Click to show Java Class Structure</summary>

```java

package cz.mcsworld.eroded.config.loot;

import me.shedaniel.autoconfig.AutoConfig;
import me.shedaniel.autoconfig.annotation.Config;
import me.shedaniel.ConfigData;
import me.shedaniel.autoconfig.annotation.ConfigEntry;

import java.util.List;

@Config(name = "ErodedWorld/loot")
public class LootConfig implements ConfigData {

    public static LootConfig get() {
        return AutoConfig.getConfigHolder(LootConfig.class).getConfig();
    }

    @ConfigEntry.Gui.Tooltip
    // Enables or disables the custom loot generation system
    public boolean enabled = true;

    @ConfigEntry.Gui.Tooltip
    // Maximum number of distinct item stacks that can be generated in a single chest
    public int maxItemsPerChest = 5;

    @ConfigEntry.Gui.Tooltip
    // Chance (0.0 to 1.0) that a naturally generated chest will be converted to an "Eroded Chest"
    public double erodedLootChance = 0.5; // 50%

    @ConfigEntry.Gui.Tooltip
    // List of possible items that can appear in Eroded Chests
    public List<LootEntry> loot = List.of(

            // FOOD - Essential for energy restoration
            entry("minecraft:bread", 4, 0.6),
            entry("minecraft:cooked_beef", 3, 0.4),
            entry("minecraft:cooked_porkchop", 3, 0.4),
            entry("minecraft:cooked_chicken", 3, 0.4),
            entry("minecraft:apple", 4, 0.5),
            entry("minecraft:golden_apple", 1, 0.05),

            // LIGHT - Crucial for surviving True Darkness
            entry("minecraft:torch", 32, 0.8),
            entry("minecraft:lantern", 2, 0.25),

            // BASIC MATERIALS - For early game crafting
            entry("minecraft:stick", 16, 0.7),
            entry("minecraft:string", 8, 0.5),
            entry("minecraft:leather", 4, 0.4),
            entry("minecraft:bone", 6, 0.4),
            entry("minecraft:coal", 12, 0.6),
            entry("minecraft:charcoal", 8, 0.5),

            // WOOD - Vital for creating structural supports (Stabilizers)
            entry("minecraft:oak_planks", 16, 0.6),
            entry("minecraft:spruce_planks", 16, 0.4),
            entry("minecraft:birch_planks", 16, 0.4),

            // TOOLS - Starting gear (Quality system applies to these)
            entry("minecraft:wooden_sword", 1, 0.3),
            entry("minecraft:wooden_pickaxe", 1, 0.3),
            entry("minecraft:wooden_axe", 1, 0.3),
            entry("minecraft:wooden_shovel", 1, 0.3),

            entry("minecraft:stone_sword", 1, 0.25),
            entry("minecraft:stone_pickaxe", 1, 0.25),
            entry("minecraft:stone_axe", 1, 0.25),
            entry("minecraft:stone_shovel", 1, 0.25),

            entry("minecraft:iron_sword", 1, 0.15),
            entry("minecraft:iron_pickaxe", 1, 0.15),
            entry("minecraft:iron_axe", 1, 0.15),
            entry("minecraft:iron_shovel", 1, 0.15),

            // RANGED - Combat from a distance
            entry("minecraft:bow", 1, 0.2),
            entry("minecraft:crossbow", 1, 0.1),
            entry("minecraft:arrow", 16, 0.4),

            // ARMOR - Essential for mutated mob encounters
            entry("minecraft:leather_helmet", 1, 0.25),
            entry("minecraft:leather_chestplate", 1, 0.25),
            entry("minecraft:leather_leggings", 1, 0.25),
            entry("minecraft:leather_boots", 1, 0.25),

            entry("minecraft:iron_helmet", 1, 0.1),
            entry("minecraft:iron_chestplate", 1, 0.1),
            entry("minecraft:iron_leggings", 1, 0.1),
            entry("minecraft:iron_boots", 1, 0.1),

            // ORES / VALUABLES
            entry("minecraft:iron_ingot", 4, 0.3),
            entry("minecraft:gold_ingot", 3, 0.2),
            entry("minecraft:diamond", 1, 0.05),
            entry("minecraft:emerald", 2, 0.1),

            // REDSTONE / TECH
            entry("minecraft:redstone", 8, 0.25),
            entry("minecraft:lapis_lazuli", 8, 0.25),
            entry("minecraft:quartz", 6, 0.2),

            // UTILITY
            entry("minecraft:bucket", 1, 0.2),
            entry("minecraft:flint_and_steel", 1, 0.15),
            entry("minecraft:fishing_rod", 1, 0.2),
            entry("minecraft:shears", 1, 0.2),

            // RARE - Low drop rates for high-value items
            entry("minecraft:enchanted_book", 1, 0.05),
            entry("minecraft:name_tag", 1, 0.05),
            entry("minecraft:saddle", 1, 0.05),

            // SPECIAL
            entry("minecraft:trial_key", 1, 0.05)
    );

    private static LootEntry entry(String item, int max, double chance) {
        LootEntry e = new LootEntry();
        e.item = item;
        e.maxStack = max;
        e.chance = chance;
        return e;
    }
}

```
</details>

---

## 🔴 Global Settings
- **`enabled`**: Toggle the custom loot generation system. If disabled, all chests will use standard Vanilla loot tables.
- **`maxItemsPerChest`**: Defines the maximum number of individual item stacks (slots) that can be populated in an Eroded Chest. (Default: `5`)
- **`erodedLootChance`**: The probability (from `0.0` to `1.0`) that a naturally spawning chest (Dungeons, Villages, Mineshafts) will be transformed into an **Eroded Chest**. (Default: `0.5` / 50%)

---

## 🎒 Loot Table Categories
The loot is balanced to provide essential survival gear. Each entry has a **Max Stack** (quantity) and a **Drop Chance**.

* **Essential Survival**:
    * High priority: **Torches**, **Bread**, and **Wooden Planks**. 
    * Low priority: **Golden Apples** and **Lanterns**.
* **Tools & Armor**:
    * Weapons and tools found in these chests are automatically processed by the **Quality System** (Poor, Standard, or Excellent).
* **Valuables**:
    * Rare resources like **Diamonds**, **Iron Ingots**, and **Enchanted Books** have low drop rates to maintain the hardcore economy.

---

> [!IMPORTANT]
> **Magical Locking:** Remember that if a chest is generated as an "Eroded" variant, it becomes **indestructible** and locked until a player interacts with it. This prevents players from simply mining the chest to get the loot without exploring.

> [!TIP]
> **Customizing Loot:** You can add any item (including those from other mods) by adding a new `entry("modid:item_name", max_count, chance)` to the list.