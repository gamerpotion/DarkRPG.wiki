> **Version scope:** DarkRPG Fabric **9.1.7** · Minecraft **1.20.1** · Fabric **0.20.1**. This guide is based on the supplied CurseForge export and its packaged settings. Server operators can customise gameplay.


# Weapons & Combat

DarkRPG is built around more active combat than vanilla Minecraft. It includes **Better Combat**, **Combat Roll**, **Simply Swords**, **Simply More**, **Simply Bows**, **Marium's Soulslike Weaponry**, **Greater Greatswords**, **DarkBlades** and the **RPG Series** equipment mods.

## Combat basics

- **Better Combat** changes melee attack handling and animations. Weapon type, attack speed and positioning matter.
- **Combat Roll** provides a mobility option. Check and configure its control key in-game.
- **Simply Swords** and related mods add weapon choices and special effects.
- **DarkBlades** includes end-game weapons, armour and tools.
- **Greater Greatswords** adds oversized tiered swords, with progression documented in the **Greatswords** FTB Quests chapter.

## Confirmed 9.1.7 combat settings

The packaged `config/bettercombat/server.json5` contains the following values:

| Setting | Value |
| --- | --- |
| `upswing_multiplier` | `0.5` |
| `allow_fast_attacks` | `true` |
| `attack_interval_cap` | `2` ticks |
| `allow_vanilla_sweeping` | `false` |
| `allow_reworked_sweeping` | `true` |
| `allow_attacking_thru_walls` | `false` |

That means Better Combat's reworked sweeping is enabled in the supplied pack configuration, while vanilla sweeping is disabled by that setting.

## Greater Greatswords progression

The Greatswords quest chapter references four tier checkpoints, **reinforced steel**, **ancient blade fragments** and a **legendary core**. It also asks players to collect swords including Iron Greatsword, Steel Greatsword, Heavy Knight Greatsword, Ember Greatsword and Frost Edge.

The chapter is a reliable progression route; see **REI and current in-game tooltips** for exact crafting costs, attack damage, special effects and upgrade requirements.

## Practical combat tips

- Practise attacks on the **Target Dummy** mod before serious fights.
- Carry healing food and any appropriate defensive or movement items.
- Keep separate loadouts for ranged, melee and spell-focused fights.
- Boss health is often much higher than vanilla expectations; see [[Bosses]].
