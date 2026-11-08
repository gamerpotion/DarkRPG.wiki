# Troubleshooting

When something goes wrong in DarkRPG, start by checking the **modpack release**, the affected system and whether the problem happens in a clean installation. The pack includes a lot of interdependent mods and custom gameplay changes; replacing individual JARs at random can introduce more problems than it solves.

## The game crashes before the menu

1. Confirm you're launching **DarkRPG Fabric for Minecraft 1.20.1**, not the Forge edition or a collection of manually mixed files.
2. Check that the launcher is using **Java 17**.
3. Try the pack as installed, without unrelated extra mods.
4. If you've changed shaders or graphics settings, test with **shaders disabled**.
5. Open the latest log or crash report and look for the first meaningful error, not just the final exit code.

The pack includes **Crash Assistant**, **ModernFix** and other stability-related mods, but a particular crash can still come from graphics drivers, incompatible additions or damaged installation files.

## Can't join a multiplayer server

| Symptom | What to check |
| --- | --- |
| **Mod mismatch / missing mods** | Your DarkRPG release must match the server's release. |
| **Registry or packet error** | Confirm both sides use the intended pack and haven't manually updated one mod. |
| **Connection timeout** | Network connection, server availability, firewall and address. |
| **You can join but features differ** | Check that custom configs, quests and datapacks match the intended server pack. |

If the problem began after an update, avoid copying an old `mods` folder over the new one. Start with a clean matching installation first.

## My Origin or class power doesn't work

**Origins** powers have different restrictions. Some require a particular situation or a free ability key. Open **O** to review your origin, then check **G**, **H** and any additional power keys in Controls.

Some abilities share keys with other mods. For example, **Comma** is used for an extra origin ability and Amethyst Imbuement vein mining in the supplied profile. Changing one binding may be all you need.

See the full [Origins & Classes](https://github.com/gamerpotion/DarkRPG/wiki/Origins-and-Classes) catalogue before assuming an origin is broken.

## Combat Roll, backpacks or spells won't respond

The supplied controls have several overlaps:

- **B:** Traveler's Backpack and Tom's Simple Storage terminal.
- **R:** Combat Roll and Bewitchment transformation ability.
- **Z:** Crawl, Xaero enlarged minimap and backpack tool cycling.
- **Backslash:** Amethyst spell casting and other addon abilities.
- **Grave key:** Liteminer and Trade Cycling.

Go to **Options → Controls → Key Binds** and give your most-used actions unique keys. The [Keybinds](https://github.com/gamerpotion/DarkRPG/wiki/Keybinds) page lists the default assignments.

## A quest won't complete

The **FTB Quests** book has different objective types. Check whether the task asks you to possess a specific item, complete a previous quest, defeat a particular mob or acknowledge some information. Completing a task and **claiming its reward** are also separate steps in many cases.

If a boss quest won't complete, compare its exact target with the expanded [Bosses](https://github.com/gamerpotion/DarkRPG/wiki/Bosses) guide. If a recipe is missing, search for the item in **REI**.

## My equipment has strange modifiers

**TieredZ** can add quality modifiers to gear. They aren't all beneficial, and two copies of the same weapon may display different stats. If an item suddenly feels weaker, read its tooltip and check the active modifier before blaming your chosen origin or skill tree.

## Chests don't have personal Lootr rewards

**Lootr** works in supported containers, but not every modded chest uses Lootr. The pack includes BetterEnd and BetterNether compatibility addons, yet special trial chests and other custom containers may still be handled differently.

If a chest appears normal, note the structure, dimension and whether it generated before the current update. Test a newly discovered location before reporting a general Lootr failure.

## A new dungeon or biome isn't appearing

New structures normally generate only in **new chunks**. If you updated DarkRPG on an older world, travel into terrain no one has explored before. Use **Explorer's Compass** or **Nature's Compass** where supported. Do not delete chunks or reset a world without a backup.

## Shaders and resource packs look wrong

DarkRPG includes **Iris** and several optional shaders, plus texture and UI resources. If you experience missing textures, incorrect menus or bad graphics performance:

1. Disable shaders and test again.
2. Confirm the desired resource packs are enabled and in the right order.
3. Check whether the problem appeared immediately after a launcher or pack update.
4. Restore the pack's intended settings before reinstalling individual rendering mods.

A shader problem isn't necessarily a problem with DarkRPG gameplay mods. Renderer, graphics driver and system differences can matter, especially on Linux.

## The game is slow or freezes while exploring

Try lower render and simulation distances, reduce particles and compare familiar terrain with freshly generated chunks. If the screen is smooth but mobs lag, the problem may be server-side rather than graphics-related.

See the [Performance Guide](https://github.com/gamerpotion/DarkRPG/wiki/Performance-Guide) for the mods included and a methodical checklist.

## Reporting a bug

A useful report includes **the DarkRPG release, singleplayer or multiplayer, the exact action that caused the issue, and the relevant log or screenshot**. If a particular item, origin, quest or dungeon is involved, name it. Logs may contain private information, so review them before sharing them publicly.

Community support: [DarkRPG Discord](https://discord.gg/uCPfPBvsRJ).

Next: [Getting Started](https://github.com/gamerpotion/DarkRPG/wiki/Getting-Started) · [Performance Guide](https://github.com/gamerpotion/DarkRPG/wiki/Performance-Guide) · [Server Setup](https://github.com/gamerpotion/DarkRPG/wiki/Server-Setup)
