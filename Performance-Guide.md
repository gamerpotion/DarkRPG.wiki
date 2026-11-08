# Performance Guide

DarkRPG has a lot going on: larger structures, more creatures, magic effects and new world generation. If your game feels slow, a few graphics and gameplay settings are worth checking before you remove mods.

## Improve FPS

Start with these changes, one at a time:

1. **Disable shaders** temporarily. If performance improves, try a lighter shader preset or reduce the shader's quality settings.
2. **Lower render distance.** You can still explore normally, but the game has less terrain to draw at once.
3. **Lower simulation distance** if you're playing singleplayer and your world feels heavy.
4. Reduce particles or other visual effects during combat if spells and boss attacks cause noticeable drops.
5. Restart the game after changing large groups of graphics settings, then test the same area again.

DarkRPG includes **Sodium** for graphics performance and **Iris** for shader support. **Sodium Extra** and **Reese's Sodium Options** provide more settings to explore.

## Stuttering while exploring

Generating a new chunk can take more work than returning to one you've already visited. DarkRPG's biome, dungeon and structure mods add to that work, so brief pauses in unexplored terrain may not mean your graphics card is the problem.

If only one world has severe stuttering, compare it with a newly created test world before changing the whole modpack.

## Memory and background programs

Make sure the launcher has enough memory for a large modpack, but don't assign all of your system RAM to Minecraft. Leave memory available for Ubuntu, Windows or whatever else you're running alongside the game.

Close unnecessary background applications when testing a performance problem, and make sure your graphics drivers are working properly.

## If you're playing on a server

Low FPS and server lag are different problems. If your screen feels smooth but mobs freeze, blocks take time to break or everyone experiences delays, the server may be struggling.

Server owners can use **spark** to investigate where time is being spent rather than guessing which mod to remove. DarkRPG also includes performance-related mods such as **Lithium**, **FerriteCore** and **ModernFix**; removing them at random can make things worse.

Next: [Troubleshooting](https://github.com/gamerpotion/DarkRPG/wiki/Troubleshooting) · [Server Setup](https://github.com/gamerpotion/DarkRPG/wiki/Server-Setup)
