# 📜 Eroded World: Command Reference

The primary command for the mod is `/eroded`. Most sub-commands require specific permission levels (OP level 2) or are intended for individual player customization.

---

## 🛠 General Commands

### `reload`
- **Syntax:** `/eroded reload`
- **Function:** Immediately reloads all configuration files from the disk.
- **Use Case:** Use this after manually editing the `.json` config files (e.g., `energy.json`, `darkness.json`) to apply changes without restarting the server.
- **Requirement:** Operator Level 2.

---

## 🖥 User Interface (UI)

### `icon`
- **Syntax:** `/eroded icon <position>`
- **Function:** Changes the screen position of the Energy HUD (the lightning bolt icons).
- **Available Positions:** - `left_down`
    - `right_down`
    - `center_down`
    - `left_up`
    - `right_up`
    - `center_up`
- **Use Case:** Allows players to move the energy bar so it doesn't overlap with other mods' UI elements or the mini-map.
- **Requirement:** Available to all players.

---

## 🔊 Audio & Sound Tuning

### `sound volume`
- **Syntax:** `/eroded sound volume <1-10>`
- **Function:** Adjusts the master volume of the "Darkness Heartbeat" effect.
- **Use Case:** If the heartbeat sound is too distracting or too quiet, players can tune it to their preference.
- **Requirement:** Available to all players.

### `sound delay`
- **Syntax:** `/eroded sound delay <1-10>`
- **Function:** Adjusts the frequency (pause) between individual heartbeat sounds.
- **Use Case:** Allows players to make the heartbeat pulse faster or slower for a better atmospheric experience.
- **Requirement:** Available to all players.

### `sound info`
- **Syntax:** `/eroded sound info`
- **Function:** Displays your current volume and delay settings in the chat.
- **Requirement:** Available to all players.

### `sound reset`
- **Syntax:** `/eroded sound reset`
- **Function:** Returns volume and delay settings to the mod's default values.
- **Requirement:** Available to all players.

---

## 👑 Administrative Commands

### `chest`
- **Syntax:** `/eroded chest`
- **Function:** Grants the player a special **Admin Loot Chest**.
- **Use Case:** This chest is pre-tagged. When placed by an admin, it is automatically indestructible and will generate high-tier "Eroded Loot" for players who find it. Ideal for creating custom dungeons.
- **Requirement:** Operator Level 2.

---

## 🔍 Debugging & Technical

### `Darkness Debug` (Keybind)
- **Default Key:** `F6`
- **Function:** Toggles the **Darkness Debug Overlay**.
- **Information Displayed:** - Eye Adaptation alpha
    - Local Light levels (Block/Sky)
    - Final darkness transparency
- **Use Case:** Essential for testing how the "True Darkness" system reacts to different light sources or biomes.