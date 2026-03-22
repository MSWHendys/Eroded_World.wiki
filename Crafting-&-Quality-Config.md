# 🛠️ Crafting & Quality Config (`crafting.json`)

This configuration governs the entire crafting overhaul, including energy costs, crafting skill progression (CG), and the item quality system. It defines how difficult it is to create high-tier gear and how much durability those items will have.

---

## 💻 Technical Implementation
For developers and advanced users, here is the structure of the configuration class with translated documentation.

<details>
<summary>🔎 Click to show Java Class Structure</summary>

```java
package cz.mcsworld.eroded.config.crafting;

import me.shedaniel.autoconfig.AutoConfig;
import me.shedaniel.autoconfig.ConfigData;
import me.shedaniel.autoconfig.annotation.Config;
import me.shedaniel.autoconfig.annotation.ConfigEntry;

@Config(name = "ErodedWorld/crafting")
public class CraftingConfig implements ConfigData {

    public static CraftingConfig get() {
        return AutoConfig
                .getConfigHolder(CraftingConfig.class)
                .getConfig();
    }

    /* =========================================================
       GLOBAL
     ========================================================= */

    @ConfigEntry.Gui.Tooltip
    // Enables or disables the entire crafting overhaul system
    public boolean enabled = true;

    /* =========================================================
       ENERGY COST SYSTEM
     ========================================================= */

    @ConfigEntry.Gui.CollapsibleObject
    public Energy energy = new Energy();

    public static class Energy {

        @ConfigEntry.Gui.Tooltip
        // Enables or disables energy consumption during crafting
        public boolean enabled = true;

        @ConfigEntry.Gui.Tooltip
        // Base crafting cost for wooden items
        public int woodCraftCost = 1;

        @ConfigEntry.Gui.Tooltip
        // Base crafting cost for stone items
        public int stoneCraftCost = 2;

        @ConfigEntry.Gui.Tooltip
        // Base crafting cost for iron items
        public int ironCraftCost = 3;

        @ConfigEntry.Gui.Tooltip
        // Base crafting cost for diamond items
        public int diamondCraftCost = 4;

        @ConfigEntry.Gui.Tooltip
        // Base crafting cost for netherite items
        public int netheriteCraftCost = 5;

        @ConfigEntry.Gui.Tooltip
        // Crafting cost for other (uncategorized) items
        public int minorCraftCost = 0;

        @ConfigEntry.Gui.Tooltip
        // Minimum possible crafting cost (after all multipliers)
        public int minimumCraftCost = 1;

        @ConfigEntry.Gui.Tooltip
        // Energy multiplier for simple recipes
        public float simpleRecipeEnergyMultiplier = 0.80f;

        @ConfigEntry.Gui.Tooltip
        // Energy multiplier for normal recipes
        public float normalRecipeEnergyMultiplier = 1.00f;

        @ConfigEntry.Gui.Tooltip
        // Energy multiplier for complex recipes
        public float complexRecipeEnergyMultiplier = 1.30f;

        @ConfigEntry.Gui.Tooltip
        // Energy multiplier when the result is of POOR quality
        public float poorQualityEnergyMultiplier = 1.10f;

        @ConfigEntry.Gui.Tooltip
        // Energy multiplier for STANDARD quality
        public float standardQualityEnergyMultiplier = 1.00f;

        @ConfigEntry.Gui.Tooltip
        // Energy multiplier for EXCELLENT quality
        public float excellentQualityEnergyMultiplier = 0.90f;
    }

    /* =========================================================
       CG (CRAFTING SKILL GAIN)
     ========================================================= */

    @ConfigEntry.Gui.CollapsibleObject
    public Cg cg = new Cg();

    public static class Cg {

        @ConfigEntry.Gui.Tooltip
        // Enables or disables the Crafting Skill Gain (CG) system
        public boolean enabled = true;

        @ConfigEntry.Gui.Tooltip
        // Base CG for crafting items with durability (tools, weapons)
        public float baseCgDamageable = 0.6f;

        @ConfigEntry.Gui.Tooltip
        // Base CG for crafting generic (non-damageable) items
        public float baseCgGeneric = 0.1f;

        @ConfigEntry.Gui.Tooltip
        // CG multiplier for simple recipes
        public float simpleRecipeCgMultiplier = 0.75f;

        @ConfigEntry.Gui.Tooltip
        // CG multiplier for normal recipes
        public float normalRecipeCgMultiplier = 1.00f;

        @ConfigEntry.Gui.Tooltip
        // CG multiplier for complex recipes
        public float complexRecipeCgMultiplier = 1.25f;
    }

    /* =========================================================
       QUALITY SYSTEM
     ========================================================= */

    @ConfigEntry.Gui.CollapsibleObject
    public Quality quality = new Quality();

    public static class Quality {

        @ConfigEntry.Gui.Tooltip
        // Enables or disables the item quality system
        public boolean enabled = true;

        @ConfigEntry.Gui.Tooltip
        // Skill value required to transition from POOR to STANDARD quality
        public float qualityPoorToStandard = 40.0f;

        @ConfigEntry.Gui.Tooltip
        // Skill value required to transition from STANDARD to EXCELLENT quality
        public float qualityStandardToExcellent = 120.0f;

        @ConfigEntry.Gui.Tooltip
        // How much the quality of input materials influences the final quality
        public float inputQualityInfluence = 15.0f;

        @ConfigEntry.Gui.Tooltip
        // If the average input quality is below this value, 
        // EXCELLENT quality cannot be achieved
        public float poorInputBlockExcellentBelow = 0.5f;

        @ConfigEntry.Gui.Tooltip
        // Durability multiplier for POOR quality items
        public float poorDurabilityMultiplier = 0.65f;

        @ConfigEntry.Gui.Tooltip
        // Durability multiplier for STANDARD quality items
        public float standardDurabilityMultiplier = 1.0f;

        @ConfigEntry.Gui.Tooltip
        // Durability multiplier for EXCELLENT quality items
        public float excellentDurabilityMultiplier = 1.4f;

        @ConfigEntry.Gui.Tooltip
        // Repair efficiency multiplier for POOR quality items
        public float poorRepairMultiplier = 0.80f;

        @ConfigEntry.Gui.Tooltip
        // Repair efficiency multiplier for STANDARD quality items
        public float standardRepairMultiplier = 1.00f;

        @ConfigEntry.Gui.Tooltip
        // Repair efficiency multiplier for EXCELLENT quality items
        public float excellentRepairMultiplier = 1.15f;
    }
}

```
</details>
---

## 🔴 Global Settings
- **`enabled`**: Main switch for the Crafting Overhaul. If set to `false`, vanilla crafting mechanics apply.

---

## ⚡ Energy Cost System (`energy`)
Determines energy consumption per craft based on material and complexity.

* **Base Costs**: Energy cost assigned to `wood`, `stone`, `iron`, `diamond`, and `netherite` items.
* **Recipe Complexity Multipliers**:
    * **`simpleRecipeEnergyMultiplier`**: Applied to basic recipes (e.g., sticks, buttons).
    * **`normalRecipeEnergyMultiplier`**: Standard energy drain for common items.
    * **`complexRecipeEnergyMultiplier`**: Higher drain for high-tier or resource-heavy recipes.
* **Quality Multipliers**: Adjusts cost based on predicted quality (Excellent crafts are more energy-efficient than Poor ones).

---

## 📈 Crafting Skill Gain (`cg`)
Controls the progression of the player's crafting expertise.

* **`baseCgDamageable`**: XP gained for crafting tools, armor, and weapons.
* **`baseCgGeneric`**: XP gained for crafting basic blocks or items.
* **Multipliers**: Complex recipes grant significantly more skill points than simple ones.

---

## 💎 Quality System (`quality`)
Defines the thresholds and effects of item quality tiers.

### Quality Thresholds
* **`qualityPoorToStandard`**: XP needed to reach Standard quality (Default: `40.0`).
* **`qualityStandardToExcellent`**: XP needed for Excellent quality (Default: `120.0`).

### Material Quality Influence
* **`inputQualityInfluence`**: Determines how much the quality of ingredients affects the final product.
* **`poorInputBlockExcellentBelow`**: Prevents crafting "Excellent" items if low-quality ingredients (below `0.5` average) are used.

### Stats Multipliers (Durability & Repair)
* **Durability**:
    * `Poor`: **0.65x**
    * `Standard`: **1.0x**
    * `Excellent`: **1.4x**
* **Repair Efficiency**: Higher quality items receive more durability back when repaired in an anvil.

---

> [!TIP]
> **Balancing Tip:** For a harder early game, set `qualityPoorToStandard` to `60.0`. This extends the time players spend using fragile, "Poor" quality tools before they master the basics.