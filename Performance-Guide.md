# Performance Guide

DarkRPG combines hundreds of projects, new biome generation, large structures, spell effects and extra mobs. That can be demanding, especially when you're exploring new terrain or using shaders. The pack already includes several performance mods, so start by adjusting settings rather than removing components blindly.

## Performance mods included

| Mod | Main purpose |
| --- | --- |
| **Sodium** | Improves the game's rendering performance. |
| **Sodium Extra** and **Reese's Sodium Options** | More graphics options and an easier settings interface. |
| **Lithium** | Optimises parts of game simulation and logic. |
| **FerriteCore** | Reduces some memory usage. |
| **ModernFix** | Various loading and memory/performance improvements. |
| **Indium** | Rendering compatibility for features that need it. |
| **Iris** | Shader-pack support. |
| **Enhanced Block Entities** | Rendering improvements for supported block entities. |
| **Clumps** | Combines experience orbs to reduce clutter. |
| **ServerCore** | Server-side performance and game-logic options. |
| **spark** | Profiling tool for diagnosing performance bottlenecks. |

Removing these mods to gain FPS can have the opposite effect or break compatibility with other components.

## Quick FPS checklist

1. **Turn off shaders** and test the same area. This distinguishes shader load from the rest of the pack.
2. **Reduce render distance**. Try a moderate value and raise it only after performance is stable.
3. **Reduce simulation distance**, especially in singleplayer if farms or mobs are causing slowdowns.
4. Lower **particles** when large spells or boss encounters cause severe drops.
5. Use Sodium's video settings to test one change at a time rather than changing everything at once.
6. Restart Minecraft after major graphics changes and compare results in the same location.

DarkRPG's bundled shader and resource-pack choices may be more demanding than the base pack. A beautiful preset isn't worth it if it makes combat unresponsive.

## How much RAM should I allocate?

A starting point for a large pack like DarkRPG is **6–8 GB of allocated memory**, assuming the computer has enough total RAM left for the operating system and other programs. Some systems may need more or less; don't allocate all available memory to Minecraft.

If Java is running out of memory, check the launcher setting and the crash log. If memory use looks stable but the game is slow, increasing RAM probably won't fix the underlying issue.

## Stuttering when you travel

The pack includes **Regions Unexplored**, large dungeon generators and other mods that expand world generation. Creating chunks for the first time can cause a temporary pause, even if returning to the same area later is smooth.

Try comparing movement in a familiar area against unexplored land. If one particular dungeon or location causes major slowdowns every time, it may be worth reporting with the structure name and what nearby machines or mobs are doing.

## FPS problems versus server lag

| What you see | Likely category | What to try |
| --- | --- | --- |
| Low frame rate while looking around | Client graphics performance | Disable shaders, lower render distance and reduce particles. |
| Stutters mainly when entering new chunks | World generation or loading | Test familiar terrain, reduce view distance and avoid flying rapidly through new chunks. |
| Mobs freeze or blocks break late but FPS looks fine | Server tick lag or connection | Check server TPS and network conditions. |
| Only one heavily automated base lags | Machine/entity load | Investigate farms, hoppers, moving machines and persistent loaded chunks. |
| Game closes when enabling shaders | Shader, driver or rendering compatibility | Test without shaders, then check Iris, driver and logs. |

## Shader troubleshooting

**Iris** is bundled for shader support, and the export includes shader packs such as **Complementary**, **BSL** and **Sildur's**. Test a lighter shader preset before assuming the game itself is broken.

On Linux, graphics driver and window-system differences can affect Iris or Minecraft launch behaviour. If the game runs normally without shaders, keep shaders disabled until you've identified the renderer or driver issue. Avoid copying random JVM options or graphics environment variables from unrelated setups.

## Improving multiplayer performance

For server owners, the first task is identifying the bottleneck. **spark** can help show whether time is being spent on entities, world generation, block entities or other work. **ServerCore**, **Lithium** and the included server-side optimisations may already address some common problems.

Common causes worth checking include farms with many entities, very large storage automation, rapid exploration of new terrain and multiple players generating distant chunks simultaneously.

Next: [Troubleshooting](https://github.com/gamerpotion/DarkRPG/wiki/Troubleshooting) · [Server Setup](https://github.com/gamerpotion/DarkRPG/wiki/Server-Setup)
