> **Version scope:** DarkRPG Fabric **9.1.7** · Minecraft **1.20.1** · Fabric **0.20.1**. This guide is based on the supplied CurseForge export and its packaged settings. Server operators can customise gameplay.


# Server Setup

This page is for people hosting a **DarkRPG Fabric 9.1.7** world. It is not an official guarantee of supported host specifications.

## Requirements from the export

| Setting | Value |
| --- | --- |
| Minecraft | **1.20.1** |
| Loader | **Fabric 0.20.1** |
| Java | **17** |
| Pack | **DarkRPG Fabric 9.1.7** |

## Basic workflow

1. Get the **matching server pack** or use a proper CurseForge server-install workflow for this release. The client export alone does not contain all downloadable JAR files.
2. Install the correct Java version and Fabric server launcher for Minecraft 1.20.1.
3. Add the server-side mods and required configuration/data files provided by the correct release. Do not blindly copy client-only mods to a dedicated server.
4. Read and accept the Minecraft EULA if you agree to it.
5. Configure `server.properties` and confirm the desired difficulty, player limit, view/simulation distance, network ports, and whitelist settings.
6. Start the server, inspect its logs for missing dependencies, and test joining with a **matching DarkRPG 9.1.7 client**.
7. Back up both **world data and configuration** before any update.

## Packaged example settings

The export's `overrides/server.properties` specifies **hard** difficulty, **survival** game mode, **PvP enabled**, **view distance 5**, **simulation distance 5**, and a **40-player maximum**. These reflect the packaged example and should not be treated as recommended values for every host. The `max-world-size=15000` property is a server world-size limit, **not** proof that a world-border command has been applied.

## Updating an existing server

- Stop the server, make a complete backup, and verify a recovery plan.
- Check version differences and remove mod JARs that were removed from the pack. Leaving obsolete mods in `mods/` can cause hard-to-diagnose issues.
- Copy updated configurations/datapacks as required and review local overrides before replacing them.
- Test first on a copy of the world, particularly if dimension or worldgen mods have changed.
- Do not overwrite permissions/claims/player data blindly.

For player-facing guidance, see [[Multiplayer]] and [[Performance Guide|Performance-Guide]].
