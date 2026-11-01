> **Version scope:** DarkRPG Fabric **9.1.7** · Minecraft **1.20.1** · Fabric **0.20.1**. This guide is based on the supplied CurseForge export and its packaged settings. Server operators can customise gameplay.


# Magic & Spellcasting

Spellcasting in DarkRPG comes from several mods and add-ons. You can build a caster, healer, battlemage, elemental specialist or hybrid warrior.

## Main magic-related mods in 9.1.7

| Mod / family | What to explore |
| --- | --- |
| **Spell Engine** and **Spell Power Attributes** | Spellcasting framework and attributes used by the RPG Series. |
| **Wizards (RPG Series)** | Arcane, fire and frost-themed casting. |
| **Paladins & Priests** | Healing, protection and holy-themed skills. |
| **Archers**, **Rogues & Warriors** | Non-magical and hybrid role integration. |
| **Witcher (RPG Series Plus)** | Witcher-inspired swords, equipment and abilities. |
| **Elemental Wizards**, **Forcemaster**, **Bard**, **Berserker** | Additional specialisations from RPG Series Plus. |
| **Amethyst Imbuement** and **Amethyst Core** | A separate enchantment/imbuement and magic-oriented progression. |
| **Bewitchment** / **Besmirchment 2** | Witchcraft, rituals and supernatural content. |
| **Runes, Jewelry and Relics** | Equipment and effects that support builds. |

## Mana in the packaged configuration

`config/rpgmana/server.json5` includes explicit configured mana costs for spells. Examples:

| Spell ID | Mana cost |
| --- | ---: |
| `wizards:arcane_bolt` | 20 |
| `wizards:arcane_blink` | 60 |
| `wizards:fireball` | 30 |
| `wizards:fire_wall` | 80 |
| `wizards:frost_shard` | 20 |
| `wizards:frost_blizzard` | 60 |
| `paladins:heal` | 20 |
| `paladins:circle_of_healing` | 70 |
| `druids:stormcall` | 80 |

The same file sets the **mana multiplier to 1.0**, **base mana bonus to 0.0**, and **mana regeneration multiplier to 1.0**. These values reflect packaged settings, not necessarily a modified public server.

## Getting started with spells

1. Inspect the **Wizards**, **Battlemage**, **Amethyst Imbuement**, **Bewitchment**, or other magic quests.
2. Search REI for relevant spell books, staffs, runes and casting equipment.
3. Read in-game spell descriptions and use the Controls menu to confirm spellcasting keybinds.
4. Balance mana costs with damage, support and mobility. Armour and jewellery can matter as much as the spell itself.

For class progression see [[Character Progression|Character-Progression]]. Exact spell item requirements vary by mod and should be checked in-game.
