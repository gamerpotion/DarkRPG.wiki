# Server Setup

DarkRPG can be played on a private server or a larger community server. For the best results, use the **official DarkRPG Fabric server pack** that matches the release your players have installed. A normal vanilla server or a folder containing only the client ZIP won't load the modpack correctly.

## Before installing

| Item | Recommendation |
| --- | --- |
| **Edition** | Minecraft Java Edition 1.20.1 |
| **Loader** | Fabric; use the version and launcher supplied or specified by the matching server pack |
| **Java** | Java 17 |
| **Server files** | The **latest matching DarkRPG Fabric server pack** from CurseForge |
| **Backups** | Keep a full copy before world updates or configuration changes |
| **Client versions** | Players should use the same DarkRPG release as the server |

**Download:** [DarkRPG files on CurseForge](https://www.curseforge.com/minecraft/modpacks/darkrpg/files). Choose the main modpack release, then look for its matching **server pack** file.

## Install a new server

1. Create an empty folder for the server. Don't mix it with an older modpack installation.
2. Extract or install the **matching server pack** as instructed in its included README.
3. Install the required Fabric server launcher if the server pack's instructions call for it.
4. Start the server using its supplied launcher or startup script.
5. If Minecraft asks you to accept the EULA, review it and accept only if you agree to the terms.
6. Edit `server.properties` for your player limit, view distance, difficulty, online mode and other server preferences.
7. Restart and wait for the server to finish loading before joining with the matching client pack.

The exact launch filename can vary by Fabric installation method. Use the startup instructions from the actual server pack rather than assuming every release has the same JAR name.

## How much memory does a server need?

Player count, exploration speed, view distance and automation matter. A small private server can start with a modest allocation, but a busy world with many players generating new structures may need substantially more resources. Watch **TPS**, memory use and profiling results rather than judging only by the number of installed mods.

**spark** is included to help investigate performance. If mobs freeze, blocks update late or multiple players report lag, profiling is more useful than blindly increasing memory or removing mods.

## Important multiplayer mods

| Feature | Included mod | What to configure |
| --- | --- | --- |
| **Chunk claims and parties** | Open Parties and Claims | Claim limits, permissions, interaction rules and party features. |
| **Teams and quest integration** | FTB Teams / FTB Quests | Team behaviour and quest progress sharing. |
| **Personal loot** | Lootr | Compatibility and how containers are shared. |
| **Teleportation** | Waystones, DarkRTP | Teleport restrictions, costs and protected areas. |
| **PvP** | PvP Toggle | Whether PvP is permitted or restricted. |
| **Player trading** | Diamond Economy, Diamond Auction House, Tom's Trading Network | Economy and trading policies. |
| **Chat and community** | Styled Chat, Styled Player List, Simple Discord Link Bot | Formatting, permissions and Discord bot setup if used. |
| **Performance monitoring** | spark, ServerCore | Monitoring and tuning. |

If you run a public server, decide how players should claim land and interact with shared farms before people begin building.

## Updating an existing world

**Back up the entire server first.** Include the world, player data, configuration, datapacks, server properties and relevant permissions or claims data.

1. Stop the server cleanly.
2. Make a full backup outside the live server folder.
3. Download the **new matching server pack**.
4. Follow its update instructions; don't assume you should keep every old JAR.
5. Check release notes for removed or replaced mods and important configuration changes.
6. Test the updated server with a copy of the world before opening it to everyone.
7. Ask players to update their clients to the same DarkRPG version.

Large world-generation changes normally appear in **new chunks**, not automatically in places players have already explored. Removing a mod from a long-running world can also affect blocks, items or entities already saved in it.

## Common setup problems

| Problem | First thing to check |
| --- | --- |
| **Missing mod or registry mismatch** | Client and server release numbers, then differing mods or configs. |
| **Server won't start** | Java version, Fabric installation, missing dependencies, and the first relevant error in the log. |
| **Server starts but nobody can connect** | Server address, port/firewall rules, host network configuration and whitelist. |
| **One area causes severe lag** | Number of entities, automation, claims/forceloads and spark profiler results. |
| **New structures don't appear** | Whether the area was generated before the update. |
| **Claims or quests behave differently after update** | Whether the correct data and configuration files were carried forward. |

## Keeping the world healthy

Encourage players to keep mob farms under control, avoid unnecessary always-loaded areas and report unusual lag near large Create machines or storage networks. Schedule regular backups, especially before major exploration or content changes.

For public-server information, see the [DarkRPG server page](https://www.gamerpotion.net/p/darkrpg.html).

Next: [Multiplayer](https://github.com/gamerpotion/DarkRPG/wiki/Multiplayer) · [Performance Guide](https://github.com/gamerpotion/DarkRPG/wiki/Performance-Guide) · [Troubleshooting](https://github.com/gamerpotion/DarkRPG/wiki/Troubleshooting)
