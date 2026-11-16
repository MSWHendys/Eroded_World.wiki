# Server & Modpack Information

Eroded World is a Minecraft Fabric survival overhaul developed by MCStoryWorld. It can be used in a compatible Fabric installation and on multiplayer servers. **The requirements for Eroded World itself are separate from the requirements of any server-specific modpack.**

## Eroded World Requirements

- A supported Minecraft Java Edition version.
- A matching Fabric Loader version.
- A compatible Fabric API release.
- The Eroded World JAR matching the Minecraft version.
- Java 21 for supported Minecraft 1.21.x builds, or Java 25 for supported Minecraft 26.x builds.

The mod contains both client and server systems; use compatible Eroded World builds on the server and connecting clients.

**Not required by Eroded World itself:** Cloth Config API and Cardinal Components API. Other mods may require them independently.

See [supported Minecraft versions](Home#supported-minecraft-versions) and [official downloads](https://modrinth.com/mod/eroded-world).

## Installing Eroded World

1. Select a supported Minecraft version and install Fabric Loader.
2. Install the matching Fabric API.
3. Download the Eroded World JAR for your exact Minecraft version from [Modrinth](https://modrinth.com/mod/eroded-world) or [CurseForge](https://www.curseforge.com/minecraft/mc-mods/eroded-world).
4. Put the JAR and required dependencies in the `mods` folder of your game or server. For multiplayer, also install the appropriate client build.
5. Start Minecraft or the server and allow the native JSON configuration files to be generated.
6. Adjust configuration only when needed. Back up your world and configuration before updating.

## Server-Specific Modpacks

A multiplayer server may use additional world-generation, building, performance or gameplay mods. **Do not assume a fixed list of third-party mods is required by every Eroded World installation.** If a server distributes its own modpack, use that server's current instructions and version list.

For MCStoryWorld server information, visit the [official website](https://mcstoryworld.cz/). The availability and content of any server-specific modpack should be verified on that site before linking to it.

## Common Issues

### Missing or incompatible dependencies

Check the Minecraft version, Fabric Loader, Fabric API, the Eroded World build, and any dependencies added by other mods. Avoid installing multiple incompatible versions of the same mod.

### Server connection failure or registry mismatch

Verify that client and server run compatible Minecraft and mod versions. Other server-side mods may add blocks, items, registries or protocols and therefore require additional matching client dependencies.

### Game or server crash

Inspect the crash report or `latest.log`, identify the first relevant dependency or startup error, and test again with a clean, compatible mod set.

## Links & Support

- [Official Eroded World website](https://mcstoryworld.cz/eroded-world/)
- [Complete guide](https://mcstoryworld.cz/instructions/)
- [Modrinth](https://modrinth.com/mod/eroded-world)
- [CurseForge](https://www.curseforge.com/minecraft/mc-mods/eroded-world)
- [GitHub Issues](https://github.com/MSWHendys/Eroded_World/issues)
- [Getting Started](Getting-Started)
- [Configuration Guide](Configuration-Guide)

**License:** Current official releases are identified as **All Rights Reserved**. Historical versions may retain different license grants; consult the files accompanying each release.
