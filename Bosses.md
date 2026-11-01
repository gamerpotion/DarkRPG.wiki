> **Version scope:** DarkRPG Fabric **9.1.7** · Minecraft **1.20.1** · Fabric **0.20.1**. This guide is based on the supplied CurseForge export and its packaged settings. Server operators can customise gameplay.


# Bosses

DarkRPG includes bosses from multiple mods: **Bosses of Mass Destruction**, **AdventureZ**, **Marium's Soulslike Weaponry**, **The Graveyard**, **Dungeon Now Loading**, **Aquamirae**, **Bewitchment**, **Besmirchment 2** and more.

## Bosses of Mass Destruction: DarkRPG's configured values

These are **not assumed vanilla/default values**. They were read directly from `config/bosses_of_mass_destruction.json5` in the 9.1.7 export:

| Boss | Packaged health | Additional notes |
| --- | ---: | --- |
| Lich | **1100 HP** | Configured XP drop: 1500; idle heal: 0.2 HP/tick. |
| Obsidilith | **850 HP** | Configured XP drop: 1000; idle heal: 0.5 HP/tick. |
| Gauntlet | **1000 HP** | Configured XP drop: 1000; idle heal: 0.5 HP/tick. |
| Void Blossom | **1100 HP** | Configured XP drop: 1000; idle heal: 0.5 HP/tick. |


The Lich's included config also sets the soul-star mechanic to **50 qualifying mob kills** (`numEntitiesKilledToDropSoulStar: 50`). This is a configuration value, not a complete summoning tutorial.

## Boss kill targets used by FTB Quests

The following identifiers appear as kill targets in the pack's **Bosses** quest chapter. Some are minibosses, creatures or challenge targets rather than traditional bosses; this is a **quest target list**, not a guarantee that each is a separately summoned boss.

| Source (entity namespace) | Target(s) in the Bosses quest chapter |
| --- | --- |
| `adventurez` | `adventurez:blackstone_golem`, `adventurez:the_eye`, `adventurez:void_shadow` |
| `amethyst_imbuement` | `amethyst_imbuement:sardonyx_elemental` |
| `aquamirae` | `aquamirae:captain_cornelia`, `aquamirae:eel` |
| `besmirchment` | `besmirchment:beelzebub` |
| `bewitchment` | `bewitchment:baphomet`, `bewitchment:herne`, `bewitchment:leonard`, `bewitchment:lilith` |
| `bosses_of_mass_destruction` | `bosses_of_mass_destruction:gauntlet`, `bosses_of_mass_destruction:lich`, `bosses_of_mass_destruction:obsidilith`, `bosses_of_mass_destruction:void_blossom` |
| `dungeonnowloading` | `dungeonnowloading:chaos_spawner`, `dungeonnowloading:fairkeeper_boros`, `dungeonnowloading:fairkeeper_ouros` |
| `graveyard` | `graveyard:lich` |
| `loot_n_explore` | `loot_n_explore:frost_monarch` |
| `minecraft` | `minecraft:elder_guardian`, `minecraft:ender_dragon`, `minecraft:warden`, `minecraft:wither` |
| `soulsweapons` | `soulsweapons:accursed_lord_boss`, `soulsweapons:chaos_monarch`, `soulsweapons:day_stalker`, `soulsweapons:draugr_boss`, `soulsweapons:moonknight`, `soulsweapons:night_prowler`, `soulsweapons:night_shade`, `soulsweapons:returning_knight` |
| `wetlands` | `wetlands:elder_gear_golem` |


## Other high-health encounters

The `config/soulsweapons/soulsweapons_boss_config.json` file specifies, among many other properties, **Returning Knight: 500 HP** and **Decaying King: 600 HP**. These reflect packaged settings; mod interactions and server changes can affect combat.

## Finding and fighting bosses

1. Open **FTB Quests → Bosses** and examine the relevant objective and its descriptions.
2. Consult the item's in-game tooltip or REI for summon items and loot where available.
3. Some bosses are encountered through exploration rather than a simple recipe.
4. Prepare appropriate weapons, armour, healing, mobility and a safe retreat plan.
5. Claim any quest rewards after completing the objective.

**No invented summon recipes:** this page deliberately does not guess summon locations, structures or item combinations that could not be verified from the modpack export. The relevant quest text and in-game information are the correct starting point.

See [[Dungeons & Structures|Dungeons-and-Structures]], [[Weapons & Combat|Weapons-and-Combat]], and [[Questing]].
