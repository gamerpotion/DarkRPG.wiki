> **Version scope:** DarkRPG Fabric **9.1.7** · Minecraft **1.20.1** · Fabric **0.20.1**. This guide is based on the supplied CurseForge export and its packaged settings. Server operators can customise gameplay.


# Multiplayer

DarkRPG includes **Open Parties and Claims**, **FTB Teams**, **FTB Ranks**, **Styled Chat**, **Minecord**, **PvP Toggle**, **Diamond Economy** and **Diamond Auction House**, plus other server-focused mods. Exactly which commands and permissions are available depends on the server.

## Protecting a base

The pack includes **Open Parties and Claims**, which supports chunk claims and parties. On the default Xaero map interface, look for claim actions associated with selected chunks; keybinds and server permissions may vary.

A claim is not a replacement for following a server's rules. Review your group's access and protection settings before sharing storage or land.

## Parties

The older DarkRPG documentation and packaged Welcome quest describe commands in the `openpac-parties` family for creating and inviting parties. These names may differ with mod versions or permissions; use the mod's **current in-game suggestions** and server documentation before typing a specific command.

## Travel and waystones

- **Waystones** supports travel through discovered or placed waystones.
- The packaged `config/waystones-common.toml` allows **waystone-to-waystone teleporting** and sets `dimensionalWarp = "ALLOW"`.
- It sets `warpStoneCooldown = 30` seconds and `warpStoneUseTime = 32` ticks.
- **DarkRTP** and the Paxi `darkrtp` datapack are included. The datapack references the `/trigger darkrtp` objective, blocks its operation in `voidz:void`, and applies a random-spread command within an approximately 9,000-block maximum spread radius.

> Teleport permissions, delays and safe destinations must be checked on your active server. Don't assume the same config is used on every public or private DarkRPG world.

## PvP

The pack includes **PvP Toggle**, but player-to-player combat also depends on the server's rules and configuration. Read local rules before fighting other players.

## Servers

For configuration and updating, see [[Server Setup|Server-Setup]]. The [DarkRPG server page](https://www.gamerpotion.net/p/darkrpg.html) is the source for published community server information.
