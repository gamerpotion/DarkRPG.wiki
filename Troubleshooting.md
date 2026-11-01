> **Version scope:** DarkRPG Fabric **9.1.7** · Minecraft **1.20.1** · Fabric **0.20.1**. This guide is based on the supplied CurseForge export and its packaged settings. Server operators can customise gameplay.


# Troubleshooting

## Game fails to launch

- Verify **Minecraft 1.20.1**, **Fabric 0.20.1** and **Java 17** for this exported release.
- Use the proper CurseForge import workflow; the ZIP is a modpack manifest, not a folder of mod JARs.
- Check `latest.log` and crash reports for the **first meaningful error**, not only the last line.
- If you manually changed mods, reproduce the problem with a clean 9.1.7 installation before blaming the pack.

## Crashes while joining a world/server

- Confirm the **server and client modpack versions match**.
- Check missing/incorrect dependencies, datapack errors, entity loading and player-related exceptions in logs.
- For Origins-related errors, make a backup before touching player data. A missing origin layer should be diagnosed from the specific stack trace and loaded datapacks.

## Boss or quest objective doesn't complete

- Check the target's **exact in-game identity**, not only its visible name.
- The Bosses chapter includes numerous mod-specific entity IDs; some objectives require the listed kill entity.
- Confirm whether the quest needs a kill, item possession, crafting, manual checkmark or previous quest dependency.
- Remember that quests may require manually claiming their rewards.

## Missing Lootr chests in BetterEnd or BetterNether

The export contains `Lootr Compatibility: BetterEnd` and `Lootr Compatibility: BetterNether`, and Paxi datapacks with Lootr conversion tags. These files show an **intended compatibility layer**, but do **not** prove actual conversion at runtime. Test with a newly generated structure and current Lootr configuration. Report non-converted chests with location and logs.

## Teleporting to VoidZ causes trouble

- Do not use unsafe assumptions about Y-coordinates in void dimensions.
- The supplied Paxi `darkrtp` functions attempt to block random teleport in `voidz:void`.
- Stop and collect the server/client logs if teleportation behaves incorrectly; avoid running repeated summons/teleports without a backup.

## FPS drops or stuttering

Start without shaders; lower render distance; profile server lag with **spark**. Read [[Performance Guide|Performance-Guide]].

## Report a reproducible issue

Include the DarkRPG version, loader, Minecraft version, singleplayer/server, what you were doing, exact error, and the relevant `latest.log`/crash report. Remove private tokens, IP addresses and other personal information before publishing logs.
