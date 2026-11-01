> **Version scope:** DarkRPG Fabric **9.1.7** · Minecraft **1.20.1** · Fabric **0.20.1**. This guide is based on the supplied CurseForge export and its packaged settings. Server operators can customise gameplay.


# Questing

**FTB Quests** is the main guided progression system. The 9.1.7 export includes **36 quest chapter files**, which are listed below. The supplied files live in `config/ftbquests/quests/chapters/`.

## How to use the quest book

1. Open the FTB Quests screen (locate the assigned key under Controls if necessary).
2. Start with **Welcome** for explanations and starter items.
3. Pick a direction: bosses, classes, magic, weapon upgrades, Create, farming, collectibles, trading or exploration.
4. Hover over objectives and rewards, and check chapter descriptions when something isn't clear.
5. Claim rewards as instructed. The global quest configuration sets `default_autoclaim_rewards: "disabled"`, so do not rely on automatic collection of every reward.

## Chapter directory — verified in 9.1.7

**Quest entry counts** below are based on the number of top-level quest records in each chapter's SNBT data, not estimates of how many items you must collect. Chapter group names are lightly normalised for readability.

| Quest group | Chapter | Quest entries |
| --- | --- | ---: |
| Introduction / Ungrouped | Welcome | 12 |
| Adventure | Alloy Forgery | 62 |
| Adventure | Backpacks | 55 |
| Adventure | Backport | 3 |
| Adventure | Bosses | 37 |
| Adventure | Create | 40 |
| Adventure | Farmer | 13 |
| Adventure | Icarus Wings | 11 |
| Adventure | Immersion | 48 |
| Adventure | Mermod | 9 |
| Adventure | Origins | 26 |
| Adventure | Skills | 6 |
| Adventure | Stagecoaches | 13 |
| Armor & Weapons | Dark Blades | 28 |
| Armor & Weapons | Dragon Loot | 21 |
| Armor & Weapons | Greatswords | 25 |
| Armor & Weapons | Simply Swords | 116 |
| Armor & Weapons | Soulslike Weaponry | 78 |
| Magic | Amethyst Imbuement | 90 |
| Magic | Battlemage | 134 |
| Magic | Bewitchment | 66 |
| Magic | Loot & Explore | 59 |
| Magic | Spell Blades & Such | 51 |
| Magic | Witcher | 20 |
| Collecting | Bounties | 51 |
| Collecting | Frames | 14 |
| Collecting | Leashes | 17 |
| Collecting | Plushies | 229 |
| Collecting | Slabs | 57 |
| Collecting | Statues | 19 |
| Collecting | Trinkets | 152 |
| Collecting | Umbrellas | 17 |
| Trading | Auctions | 4 |
| Trading | Casino | 5 |
| Trading | Shop | 29 |
| Trading | Stables | 21 |


## Recommended paths

- **New players:** Welcome → Origins → Skills → Simply Swords or Wizards-related chapters.
- **Boss hunters:** Bosses → Bounties → Soulslike Weaponry → Loot & Explore.
- **Crafters:** Create → Alloy Forgery → Amethyst Imbuement → Dark Blades / Greatswords.
- **Collectors:** Trinkets → Plushies → Statues → Frames → Immersion.
- **Traders:** Auctions → Shop → Casino (only if you choose to use those mechanics).

These are **suggested paths**, not hard requirements. Some quest dependencies do enforce unlocks; check the quest UI for the exact prerequisites.

## Pack-specific caveat

The **Welcome** chapter contains an old reference to `/trigger darkunbug`. Version 9.1.7 also includes **DarkRPG Tweaks**, with menu properties reporting **1.0.0-beta4**. Because the export does not include the compiled mod source or runtime command registry, do **not** assume the legacy command remains supported. Use the current in-game commands/help rather than relying on that old line of quest text.

For class and weapon guidance, see [[Character Progression|Character-Progression]], [[Weapons & Combat|Weapons-and-Combat]], [[Magic & Spellcasting|Magic-and-Spellcasting]] and [[Crafting & Upgrading|Crafting-and-Upgrading]].
