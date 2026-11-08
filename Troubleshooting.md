# Troubleshooting

If something isn't working in DarkRPG, start by checking that you've installed the complete modpack and that your client matches the world or server you're trying to join.

## Minecraft won't launch

**Use a fresh installation of the latest DarkRPG Fabric release.** Don't mix newer and older mods in the same folder. The pack is made for Minecraft 1.20.1 on Fabric, not Forge.

If you've added extra mods, test without those additions first. A missing dependency or conflicting graphics mod can stop Minecraft before you reach the main menu.

## Can't join a server

Make sure your client and the server use **matching releases**. A small difference between versions can be enough to cause a failed connection, especially after a mod update.

If the server has just updated, check whether your launcher installed the new pack into the correct profile. Avoid copying individual mod files into an older installation.

## An origin or class isn't behaving correctly

Some origins have requirements or drawbacks that aren't immediately obvious. Check the in-game description and your **Origins** ability keybinds.

If an origin selection screen is missing, or a previously selected origin disappears after an update, don't keep changing player data to guess at a fix. Back up the world and report what happened.

## A quest won't complete

Open the quest and read the task closely. A quest may require an item, a crafting action, a specific enemy kill or a previous quest. For boss quests, make sure you've defeated the actual target rather than another mob with a similar name.

Also check whether the reward is waiting to be claimed in **FTB Quests**.

## A chest doesn't have personal loot

DarkRPG uses **Lootr** in supported structures, but not every modded chest necessarily uses it. If a chest appears ordinary, that doesn't always indicate a broken installation. If you suspect a compatibility problem, test with a newly generated structure and report which structure and dimension it appeared in.

## Shaders, resource packs or FPS problems

Try loading the game **without shaders** first. Check that your selected resource packs are still enabled after an update, and use [Performance Guide](https://github.com/gamerpotion/DarkRPG/wiki/Performance-Guide) to work through graphics settings.

## How to report a problem

When asking for help, include the DarkRPG version, whether you're in singleplayer or on a server, what you were doing and any error message. A `latest.log` or crash report is useful for launch and crash problems. Remove private details before sharing a log publicly.

For community help, visit the [DarkRPG Discord](https://discord.gg/uCPfPBvsRJ).
