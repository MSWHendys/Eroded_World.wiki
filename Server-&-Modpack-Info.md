# Server & Modpack Information

**Eroded World** was created as the core gameplay mod for the official **Mcstoryworld.cz** Minecraft server.

The server uses a curated Fabric modpack to make sure all players share the same gameplay systems, world generation, recipes, blocks, items, and client-side experience. For the best and safest setup, players should download the full modpack from the official website instead of installing the required mods manually.

---

## About Mcstoryworld.cz

**Mcstoryworld** is a Czech Minecraft community focused on atmospheric survival, story-driven gameplay, and challenging world progression.

On the server, **Eroded World** controls many of the main survival mechanics, including:

- energy and stamina,
- mining consequences,
- cave collapse danger,
- darkness-based threats,
- territory pressure,
- death recovery,
- special items and blocks,
- custom loot and progression systems.

> [!IMPORTANT]
> **Official links**
>
> **Website:** [mcstoryworld.cz](https://mcstoryworld.cz)  
> **Download the full modpack:** [mcstoryworld.cz/#download](https://mcstoryworld.cz/#download)

---

## Recommended Installation Method

The easiest and most reliable way to join the server is to download the official modpack.

Manual installation is possible, but not recommended unless you know exactly which versions of the required mods are currently used by the server.

> [!WARNING]
> Missing or outdated required mods may cause a **Registry Mismatch** error and prevent you from joining the server.

---

## Mandatory Mods

The following mods are required by the server. They must be installed in your `mods` folder with compatible versions.

### Core Libraries & Frameworks

- **Fabric API**  
  Core Fabric library required by most Fabric mods.

- **Cloth Config API**  
  Used for mod configuration screens and configurable gameplay systems.

- **Cardinal Components API**  
  Provides component-based data support for mods.

- **GlitchCore**  
  Library required by world generation and content mods.

- **Library Ferret**  
  Utility library required by some modpack content.

---

### World, Content & Gameplay

- **Eroded World** — *Core server gameplay mod*  
  Adds the main survival systems used by the Mcstoryworld.cz server.

- **Biomes O' Plenty**  
  Adds new biomes and world generation content.

- **TerraBlender**  
  Required for biome integration and world generation support.

- **Traveler's Backpack**  
  Adds backpacks and portable storage.

- **Farmer's Delight Refabricated**  
  Expands farming, cooking, and food progression.

- **More Delight**  
  Adds extra Farmer's Delight content and food variety.

---

### Construction Mods

These mods expand building options and decoration.

- **Macaw's Bridges**
- **Macaw's Roofs**
- **Macaw's Fences and Walls**
- **Macaw's Stairs**

---

## Recommended Client Mods

These mods are not required for the server connection itself, but they are strongly recommended for better performance, visibility, atmosphere, and usability.

### Performance

- **Sodium**  
  Major FPS improvement for Fabric clients.

- **ImmediatelyFast**  
  Improves rendering performance.

- **Entity Culling**  
  Reduces rendering load by hiding entities that are not visible.

---

### Atmosphere & Lighting

- **LambDynamicLights**  
  Recommended for exploring dark areas with a torch or light source in hand.

- **Sound Physics Remastered**  
  Adds more immersive cave echoes and environmental sound behavior.

---

### Interface & Utilities

- **REI — Roughly Enough Items**  
  Helps players view recipes and item uses.

- **Jade**  
  Displays information about blocks, entities, and modded content.

- **AppleSkin**  
  Shows hunger, saturation, and food-related information.

---

### Visual Enhancements

- **Skin Layers 3D**  
  Improves player skin rendering.

- **No Chat Reports**  
  Removes the vanilla chat reporting interface.

---

## How to Join the Server

1. Install the correct **Minecraft Java Edition** version used by the server.
2. Install the correct **Fabric Loader** version.
3. Download the official modpack from [mcstoryworld.cz](https://mcstoryworld.cz).
4. Place all required mods into your `mods` folder, or import the modpack into your launcher.
5. Launch the game using the Fabric profile.
6. Join the Mcstoryworld.cz server.

> [!TIP]
> Using the official modpack is the safest option. It helps avoid missing mods, wrong versions, dependency issues, and Registry Mismatch errors.

---

## Why Is the Modpack Required?

The server uses many custom and modded systems that must exist on both the server and the client.

This includes:

- custom items,
- custom blocks,
- custom registries,
- world generation content,
- modded biomes,
- custom recipes,
- custom loot behavior,
- custom networking,
- client-side HUD and overlay features.

If the client does not have the same required mods as the server, Minecraft cannot safely synchronize the world and the connection may be rejected.

---

## Common Connection Issues

### Registry Mismatch

This usually means that the client is missing one or more required mods, or that a mod version does not match the server.

**Recommended fix:**  
Download the latest official modpack from the Mcstoryworld.cz website and replace your current mod setup with the official one.

---

### Missing Dependency

This means that one installed mod requires another mod that is not present.

**Recommended fix:**  
Check that all mandatory libraries are installed, especially:

- Fabric API
- Cloth Config API
- Cardinal Components API
- TerraBlender
- GlitchCore
- Library Ferret

---

### Client Crash on Startup

This can be caused by:

- wrong Minecraft version,
- wrong Fabric Loader version,
- incompatible mod version,
- missing dependency,
- duplicate mods,
- outdated config files.

**Recommended fix:**  
Start from a clean modpack installation.

---

## Manual Installation Notice

Manual installation is not the preferred method.

The official modpack may include specific versions, configs, dependencies, and client-side recommendations that are important for the intended server experience.

Only install the mods manually if you are comfortable troubleshooting Fabric modpacks.

---

## Support & Bug Reports

The **Eroded World** mod is developed by **MSWHendys** for the Mcstoryworld.cz server.

For bugs, crashes, technical problems, or modpack support, contact us through the official support email:

📬 **[mcstoryworld@gmail.com](mailto:mcstoryworld@gmail.com)**

When reporting an issue, please include:

- Minecraft version,
- Fabric Loader version,
- modpack version,
- crash report or latest log,
- short description of what happened,
- steps to reproduce the issue, if possible.

---

## Related Wiki Pages

- [Getting Started](Getting-Started)
- [Core Systems](Core-Systems)
- [Energy](Energy)
- [Darkness](Darkness)
- [Mining & Collapse](Mining-&-Collapse)
- [Territory System](Territory-System)
- [Loot System](Loot-System)
- [Death System](Death-System)
- [Commands](Commands)
- [FAQ](FAQ)