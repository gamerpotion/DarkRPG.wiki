> **Version scope:** DarkRPG Fabric **9.1.7** · Minecraft **1.20.1** · Fabric **0.20.1**. This guide is based on the supplied CurseForge export and its packaged settings. Server operators can customise gameplay.


# Performance Guide

DarkRPG is a large modpack with extra dimensions, structures, AI and particle-heavy content. Hardware needs vary with shaders, render distance, world generation and server load.

## Included optimisation-related mods

The 9.1.7 manifest includes **Sodium**, **Lithium**, **FerriteCore**, **ModernFix**, **ServerCore**, **Neruina**, **Indium**, **Cull Leaves**, **Farsight**, **Clumps** and other performance/compatibility utilities. Avoid installing duplicate performance mods without checking compatibility.

## Recommended troubleshooting sequence

1. **First test without shaders.** DarkRPG includes Iris and several shader-pack project entries; shader selection can significantly affect GPU performance.
2. Reduce **render distance** and check FPS, then change simulation distance if needed.
3. Update graphics drivers if a compatibility problem is identified, but avoid changing drivers as the first troubleshooting step.
4. Keep memory allocation reasonable for your machine. Too little memory causes problems; excessively large heaps can also cause long garbage-collection pauses.
5. Use a new test world to distinguish graphics/performance problems from old-world chunk or data problems.
6. On a dedicated server, profile lag with **spark** rather than guessing which mod is responsible.

## World generation and server lag

Multiple structure generators are present in 9.1.7. First-time exploration of fresh chunks can be heavier than revisiting existing areas. Consider pre-generating a sensible area if your server toolchain supports it, and monitor MSPT/TPS during exploration.

The included `overrides/server.properties` example sets `view-distance=5` and `simulation-distance=5`, but those may not match your active server. The file also has `max-players=40`; **this is a configuration setting, not a tested concurrency promise**.

## Avoid blanket mod removals

A library or seemingly small dependency may be required by several gameplay mods. Make a world backup and verify dependencies before removing anything. See [[Troubleshooting]] and [[Installed Mods|Installed-Mods]].
