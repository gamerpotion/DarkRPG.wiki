> **Version scope:** DarkRPG Fabric **9.1.7** · Minecraft **1.20.1** · Fabric **0.20.1**. This guide is based on the supplied CurseForge export and its packaged settings. Server operators can customise gameplay.


# Dimensions

Minecraft's Overworld, Nether and End remain important, but DarkRPG changes them significantly and adds additional content.

## Confirmed world and dimension-related mods

| Place or environment | Notable mods |
| --- | --- |
| **Overworld** | Regions Unexplored, Geophilic, Better Villages, structure and dungeon mods. |
| **Nether** | BetterNether, YUNG's Better Nether Fortresses, Nether's Delight. |
| **End** | BetterEnd, YUNG's Better End Island, Awesome Dungeon End edition. |
| **Void dimension** | VoidZ. |
| **Special encounters** | AdventureZ and other boss mods introduce encounters tied to exploration. |

## VoidZ warning

The supplied `config/voidz.json5` has `allow_boss_respawn: false`. The included **darkrtp** datapack also checks for `voidz:void` before allowing its random teleport operation.

> VoidZ is hazardous. The precise way to enter or exit, and which actions are blocked, should be checked against your active world and server configuration. Avoid assuming generic teleport commands will provide a safe landing.

## BetterEnd and BetterNether

Both are installed in 9.1.7. They add considerable exploration content, and DarkRPG includes Paxi compatibility packs intended for Lootr conversion in their areas. The presence of these compatibility datapacks **does not itself prove every chest becomes a Lootr chest**.

See [[Dungeons & Structures|Dungeons-and-Structures]], [[Bosses]] and [[Troubleshooting]].
