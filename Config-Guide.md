# ⚙️ Configuration Guide

Eroded World is highly customizable to fit any playstyle, from casual survival to hardcore horror. After the first run, all configuration files are generated in the `/config/ErodedWorld/` folder.

---

## 🛠️ How to Configure
You have two ways to modify the settings:
1. **Manual Edit:** Open the `.json` files in the `/config/ErodedWorld/` directory using any text editor.
2. **In-Game UI:** Use the **Cloth Config API** menu (requires ModMenu) to edit settings directly in Minecraft.

> [!IMPORTANT]
> To apply changes made in JSON files without restarting the server, use the command:  
> `/eroded reload`

---

## 📂 Configuration Files
Click on a category below to see the full technical documentation and detailed parameter descriptions.

### ⚡ [Energy & Stamina](Energy-&-Stamina-Config) (`energy.json`)
Controls the core resource of the mod, including max energy, regeneration rates, food values, and fatigue thresholds.

### 🌍 [Territory & Ecosystem](Territory-&-Ecosystem-Config) (`territory.json`)
Manages the world's reaction to players, threat levels, cave collapses, nature degradation, and spawn protection.

### ⚒️ [Crafting & Quality](Crafting-&-Quality-Config) (`crafting.json`)
Defines the energy costs for crafting different material tiers and governs the Item Quality system (Poor to Excellent).

### 🌑 [Darkness & Atmosphere](Darkness-&-Atmosphere-Config) (`darkness.json`)
Fine-tunes the "True Darkness" visual effects, the heartbeat audio system, and the "Light Eater" mob behavior.

### 🧭 [Death & Soul Recovery](Death-&-Soul-Recovery-Config) (`death.json`)
Configures the Soulbound Compass behavior, Death Chest protection timers, and death site visuals.

### ⚔️ [Combat & Movement](Combat-&-Movement-Config) (`combat.json`)
Settings for tactical combat mechanics, including the "Double-Tap" dodge and energy consumption during sprinting.

### 📦 [Loot System](Loot-System-Config) (`loot.json`)
Configure the "Eroded Loot" generation, drop chances for various items, and chest locking mechanics.

---

> [!TIP]
> **First time setup?** We recommend keeping the default values for the first few days of gameplay to get a feel for the mod's balance before making drastic changes.