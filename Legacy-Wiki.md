# Legacy Wiki — Archived DarkRPG Documentation

> **Historical archive.** These are the original pages that were present in the DarkRPG GitHub Wiki before its 9.1.7 documentation overhaul. Text has been preserved as source material, with headings adjusted for a single page and internal wiki links redirected to the archived sections when possible. Some commands, mods, statistics and links are obsolete. For current instructions, see [[Home]].

## Original wiki contents

- [Home](#legacy-home)
- [(B) Installed Mods](#legacy-b-installed-mods)
- [(C1) How To Install The Modpack](#legacy-c1-how-to-install-the-modpack)
- [(C2) How To Set Up a Server](#legacy-c2-how-to-set-up-a-server)
- [(C3) How to Reduce Lag on server](#legacy-c3-how-to-reduce-lag-on-server)
- [(C4) How To Update a Server](#legacy-c4-how-to-update-a-server)
- [(D) How To Play](#legacy-d-how-to-play)
- [(E1) Questing](#legacy-e1-questing)
- [(E2) Casino](#legacy-e2-casino)
- [(F) Magic](#legacy-f-magic)
- [(G) Origins](#legacy-g-origins)
- [(H) Bosses](#legacy-h-bosses)
- [(I) RTP, Flight, Travel](#legacy-i-rtp-flight-travel)
- [(J1) Claims](#legacy-j1-claims)
- [(J2) Party and Guild System](#legacy-j2-party-and-guild-system)
- [(K) Useful Keybinds](#legacy-k-useful-keybinds)
- [(Z) A Good Text Editor](#legacy-z-a-good-text-editor)


---

<a id="legacy-home"></a>

## Original page: Home

Welcome to the DarkRPG wiki!

This wiki will serve as a mini guide for using the DarkRPG Fabric Modpack and how to play it.

Use the menu on the right hand side to navigate through the different pages

Download - https://www.curseforge.com/minecraft/modpacks/darkrpg

Changelog - https://www.gamerpotion.net/2022/03/update-darkrpg-modpack-version-21.html

Server Land page - https://www.gamerpotion.net/p/darkrpg.html

Discord - https://discord.gg/uCPfPBvsRJ

![](https://cf.way2muchnoise.eu/full_515345_downloads.svg)

<a href="https://www.patreon.com/gamerpotion"> <img src="https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEggtcvOuB4xrsEjYO5XoY8HO_HRrX0aWOVR_7qy88C_bhh6lIM2wG6LK73iK5CEaGGCY3s-rHksPY9rwXK9ArnmiO8d3MuvguW4kT9m_E2crF6Q-BYskffm1FE6rEUZD_rPxw8hxauy3SDQUZeNJ3o4z-j9gKoHcPXe7n9fMjBJkx_a-ZExF7KnFMGi/w640-h192/becomepatron.png"/> </a>

---

<a id="legacy-b-installed-mods"></a>

## Original page: (B) Installed Mods

There are over 100+ mods installed in this pack.

This list changes from time to time depending on new mods being added or older ones being removed.

For the most up to date list go here - https://www.curseforge.com/minecraft/modpacks/darkrpg/relations/dependencies

---

<a id="legacy-c1-how-to-install-the-modpack"></a>

## Original page: (C1) How To Install The Modpack

The easiest way to install DarkRPG Fabric Edition is to use the CurseForge Client

Head over to - https://download.curseforge.com/

Download and install the app.

Then once you have set everything up and input your account details, under the Minecraft section, click on "Search Modpacks"
search for "darkrpg" and download the modpack by clicking on install. The installation time will depend on your internet connection.

Once installation is complete it will show the modpack logo in the 'My Modpacks' section and have a 'Play' button.

After installation is complete, click on the Play button. This will launch a vanilla Minecraft window, then click on Play in the vanilla Minecraft window to load into the game.

***

Support for custom launchers is not given but if you do want to use a custom launcher, PolyMC can also be used, which allows you to install the modpack by importing the zip file. This method can also be used on other custom launchers.

Get the latest Modpack Zip file and Server Pack file from here - https://www.curseforge.com/minecraft/modpacks/darkrpg/files

***

Note: This is a modpack (collection of mods) and will not function as a regular mod if you place the file in the mods folder.

---

<a id="legacy-c2-how-to-set-up-a-server"></a>

## Original page: (C2) How To Set Up a Server

There are several ways you can play DarkRPG on a server

First of all make sure you have the modpack installed - https://github.com/gamerpotion/DarkRPG/wiki/(C1)-How-To-Install-The-Modpack

The Serverpack can be obtained from - https://www.curseforge.com/minecraft/modpacks/darkrpg/files

If the latest version is not showing, then check out the #files section from the official discord - https://discord.gg/uCPfPBvsRJ

***

Method #1 Localhost Method

The first method involves setting up a localhost server. Get the serverpack from https://www.curseforge.com/minecraft/modpacks/darkrpg/files (click into a modpack file name and serverpack will show up at the bottom section)

(Note: Make sure your Java is up to date. It is recommended to get Adoptium OpenJDK - https://adoptium.net/temurin/releases/?version=17)

Extract the serverpack to your desktop or a known location.

Serverpack formatting has now changed. For a detailed explanation on how to run the serverpack on your local machine, please refer to https://www.gamerpotion.net/2025/08/how-to-install-minecraft-modpack-server.html

***

Method #2 Server Hosting

The second method involves using a Minecraft Server Hosting service. It is recommended you use a reliable service such as [BisectHosting](https://www.bisecthosting.com/gamerpotion) as it will include one-click pre-installed versions of DarkRPG.

Go to https://www.bisecthosting.com/gamerpotion and use the code 'gamerpotion' to get your 25% off deal.  It is recommended to set up a server that has at least 8gb or more ram if you are planning on playing with more than 10 people.  You can test and see how the 6gb ram option works but it may be limited to 1-4 players.

If you are using Bisect Hosting, then simply go to the Modpack menu and install the latest version of DarkRPG Fabric under the CurseForge section. Then open the modpack on your system and go to the 'MMO' section and add a server to the list giving it your new server's IP address.

If using another host, or if you want to upload your own files, make sure you use a FTP client to upload all the files properly. The serverpack is more than 200mb so make sure each file is uploaded as this may lead to problems if there are missing files.  You will need to check which file the hosting company is using to launch the server and it may need to be renamed, for example - `fabric-server-launch.jar` may need to be called something else depending on the server hosting requirements. After you have manually uploaded all the files/folders from the serverpack to your host, run the server making sure you see a 'done' or 'started' message in the console. Then launch the modpack and add the server IP address in the MMO section.

***

---

<a id="legacy-c3-how-to-reduce-lag-on-server"></a>

## Original page: (C3) How to Reduce Lag on server


Lag can be a major issue when running a Modded Fabric server. You will not see performance of a Spigot or Bukkit server when using modded Fabric. Things will be more laggy depending on higher player count and large entity counts.

The DarkRPG modpack already comes with a lot of server mods to prevent lag. Most of these are also pre-configured to work out of the box.

Some steps you can ensure to reduce lag are:-
- change render distance on server to 5 or even 4...
- reduce world size to 20000 and set a world border - https://shockbyte.com/billing/knowledgebase/135/How-to-Set-Up-a-World-Border.html
- change the LimitedSpawn mod config and lower the count if users are using too many mob farms
- pre-generate your server before letting your frends join. The pack comes with a mod called Chunky that helps with pre-generating the world. Go to https://www.curseforge.com/minecraft/mc-mods/chunky-pregenerator to see how to configure this. This method can take a long time so it is recommended to run this overnight making sure server auto-restarts are switched off.

Finally, you may wish to use my settings for ServerCore to further improve your server's performance. Note: these settings are heavily geared on improving performance.
Close down your server if it's running.
Open your config folder in your server's directory, then go inside the `servercore` folder, then look for `config.yml`,
Delete everything inside that file and copy/paste the following:-

```

# The main configuration file for ServerCore.
# Most of these settings can be reloaded without restarting using /servercore reload.

# Most miscellaneous feature toggles.
features:
  # Stops the server from loading spawn chunks.
  disable-spawn-chunks: true
  # Prevents lagspikes caused by players moving into unloaded chunks.
  prevent-moving-into-unloaded-chunks: true
  # The amount of ticks between auto-saves when /save-on is active.
  autosave-interval: 12000
  # The fraction that decides the chance of experience orbs being able to merge with each other. (1 = 100%, 40 = 2.5%)
  # Note that just like in vanilla, experience orbs will still need to be of the same size to actually merge.
  xp-merge-fraction: 40
  # The radius in blocks that experience orbs will merge at.
  xp-merge-radius: 0.5
  # The radius in blocks that items will merge at.
  item-merge-radius: 0.5
  lobotomize-villagers:
    # Makes villagers tick less often if they are stuck in a 1x1 space.
    enabled: true
    # Decides the interval in between villager ticks when lobotomized.
    tick-interval: 20


# Automatically modifies dynamic settings based on the server performance.
dynamic:
  # Enables dynamic performance checks.
  enabled: true
  # The average MSPT to target.
  target-mspt: 35
  # The settings that will be decreased when the server is overloaded, in the specified order.
  # Removing a setting from the list will disable it.
  # ► max = The maximum value the server will increase the setting to.
  # ► min = The minimum value the server will decrease the setting to.
  # ► increment = The amount the setting will be increased or decreased by.
  # ► interval = The amount of seconds between each check to increase or decrease.
  dynamic-settings:
    - setting: 'CHUNK_TICK_DISTANCE'
      max: 10
      min: 2
      increment: 1
      interval: 15

    - setting: 'MOBCAP_PERCENTAGE'
      max: 100
      min: 30
      increment: 10
      interval: 15

    - setting: 'SIMULATION_DISTANCE'
      max: 10
      min: 2
      increment: 1
      interval: 15

    - setting: 'VIEW_DISTANCE'
      max: 10
      min: 4
      increment: 1
      interval: 150


# A special mobcap that only affects the breeding of animals and villagers.
breeding-cap:
  # Enables breeding caps.
  enabled: true
  # The breeding cap for villagers.
  # ► limit = The limit of mobs of the same type within range. Setting this to negative will disable the breeding cap.
  # ► range = The range it will check for entities of the same type.
  villagers:
    limit: 20
    range: 64

  # The breeding cap for animals.
  # Note that this cap only checks for animals of the same type.
  # If the limit is 32 you can still breed 32 cows and 32 pigs next to each other.
  animals:
    limit: 20
    range: 64


# Gives more control over mob spawning.
mob-spawning:
  # Mobcap settings for zombie reinforcements.
  # ► enforce-mobcaps = Whether to enforce mobcaps for this type of mobspawning.
  # ► additional-capacity = Additional capacity for this specific mobcap. Decides how much it can spawn over the regular mobcap.
  # It is recommended to allow them to spawn a bit over the regular mobcap as they would otherwise never get a chance to spawn.
  zombie-reinforcements:
    enforce-mobcap: false
    additional-capacity: 32

  # Mobcap settings for zombified piglin spawning from nether portal random ticks.
  nether-portal-randomticks:
    enforce-mobcap: false
    additional-capacity: 32

  # Mobcap settings for mobs spawned from monster spawners.
  monster-spawners:
    enforce-mobcap: false
    additional-capacity: 32

  # A list of mob categories with their respective mobcap and spawn interval.
  # ► category = The vanilla spawn category.
  # ► mobcap = The maximum amount of entities in the same category that can spawn near a player.
  # ► spawn-interval = The interval between spawn attempts in ticks. Higher values mean less frequent spawn attempts.
  categories:
    - category: 'MONSTER'
      mobcap: 70
      spawn-interval: 1

    - category: 'CREATURE'
      mobcap: 10
      spawn-interval: 400

    - category: 'AMBIENT'
      mobcap: 15
      spawn-interval: 1

    - category: 'AXOLOTLS'
      mobcap: 5
      spawn-interval: 1

    - category: 'UNDERGROUND_WATER_CREATURE'
      mobcap: 5
      spawn-interval: 1

    - category: 'WATER_CREATURE'
      mobcap: 5
      spawn-interval: 1

    - category: 'WATER_AMBIENT'
      mobcap: 20
      spawn-interval: 1


# Settings for commands and their formatting.
commands:
  # Enables the /servercore status command.
  status-enabled: false
  # Enables the /mobcaps command.
  mobcaps-enabled: false
  colors:
    # The colors used in command feedback. You can use hex codes or minecraft legacy color names.
    # The primary color is the most used color in command feedback.
    primary: 'dark_aqua'
    # The secondary color is used for highlighting important information, like values.
    secondary: 'green'
    # The tertiary color is mostly used for text in titles.
    tertiary: 'aqua'


# Activation range can drastically reduce the amount of lag caused by ticking entities.
# It does this by cleverly skipping certain entity ticks based on the distance to players and other factors, like immunity checks.
# Immunity checks determine whether an entity should be ticked even when it's outside the activation range, like for example when it is falling or takes damage.
# Note: while this is a very powerful feature, it can still slow down mobfarms and break very specific technical contraptions.
activation-range:
  # Enables activation range.
  enabled: true
  # Briefly ticks entities newly added to the world for 10 seconds (includes both spawning and loading).
  # This gives them a chance to properly immunize when they are spawned if they should be. Can be helpful for mobfarms.
  tick-new-entities: true
  # Enables vertical range checks. By default, activation ranges only work horizontally.
  # This can greatly improve performance on taller worlds, but might break a few very specific ai-based mobfarms.
  use-vertical-range: true
  # Skips 1/4th of entity ticks whilst not immune.
  # This affects entities that are within the activation range, but not immune (for example by falling or being in water).
  skip-non-immune: true
  # Allows villagers to tick regardless of the activation range when panicking.
  villager-tick-panic: false
  # The time in seconds that a villager needs to be inactive for before obtaining work immunity (if it has work tasks).
  villager-work-immunity-after: 20
  # The amount of ticks an inactive villager will wake up for when it has work immunity.
  villager-work-immunity-for: 20
  # A list of entity types that should be excluded from activation range checks.
  excluded-entity-types:
    - 'minecraft:warden'
    - 'minecraft:ghast'
    - 'minecraft:hopper_minecart'
  # The activation type that will get assigned to any entity that doesn't have a custom activation type.
  # ► activation-range = The range an entity is required to be in from a player to be activated.
  # ► tick-interval = The interval between 'active' ticks whilst the entity is inactive. Negative values will disable these active ticks.
  # ► wakeup-interval = The interval between inactive entity wakeups in seconds.
  # ► extra-height-up = Allows entities to be ticked when far above the player when vertical range is in use.
  # ► extra-height-down = Allows entities to be ticked when far below the player when vertical range is in use.
  default-activation-type:
    activation-range: 16
    tick-interval: 20
    wakeup-interval: -1
    extra-height-up: false
    extra-height-down: false

  # A list of custom activation types.
  # ► name = The name of the activation type.
  # ► entity-matcher = A list of conditions to filter entities. Only one of these conditions needs to be met for an entity to match.
  # ► If an entity matches multiple activation types, the one highest in the list will be used. The conditions accept the following formats:
  #   - Entity type matching    |   Uses the entity type's identifier.  |  'minecraft:zombie' matches zombies, but for example not husks or drowned.
  #   - Typeof class matching   |   Uses the 'typeof:' prefix.          |  'typeof:monster' matches all monsters.
  # ► Available typeof classes: mob, monster, raider, neutral, ambient, animal, water_animal, flying_animal, flying_monster, villager.
  custom-activation-types:
    - name: 'raider'
      activation-range: 48
      tick-interval: 20
      wakeup-interval: 20
      extra-height-up: true
      extra-height-down: false
      entity-matcher:
        - 'typeof:raider'

    - name: 'water'
      activation-range: 16
      tick-interval: 20
      wakeup-interval: 60
      extra-height-up: false
      extra-height-down: false
      entity-matcher:
        - 'typeof:water_animal'

    - name: 'villager'
      activation-range: 16
      tick-interval: 20
      wakeup-interval: 30
      extra-height-up: false
      extra-height-down: false
      entity-matcher:
        - 'typeof:villager'

    - name: 'zombie'
      activation-range: 16
      tick-interval: 20
      wakeup-interval: 20
      extra-height-up: true
      extra-height-down: false
      entity-matcher:
        - 'minecraft:zombie'
        - 'minecraft:husk'

    - name: 'monster-below'
      activation-range: 32
      tick-interval: 20
      wakeup-interval: 20
      extra-height-up: true
      extra-height-down: true
      entity-matcher:
        - 'minecraft:creeper'
        - 'minecraft:slime'
        - 'minecraft:magma_cube'
        - 'minecraft:hoglin'

    - name: 'flying-monster'
      activation-range: 48
      tick-interval: 20
      wakeup-interval: 20
      extra-height-up: true
      extra-height-down: false
      entity-matcher:
        - 'minecraft:ghast'
        - 'minecraft:phantom'

    - name: 'monster'
      activation-range: 32
      tick-interval: 20
      wakeup-interval: 20
      extra-height-up: true
      extra-height-down: false
      entity-matcher:
        - 'typeof:monster'

    - name: 'animal'
      activation-range: 16
      tick-interval: 20
      wakeup-interval: 60
      extra-height-up: false
      extra-height-down: false
      entity-matcher:
        - 'typeof:animal'
        - 'typeof:ambient'

    - name: 'creature'
      activation-range: 24
      tick-interval: 20
      wakeup-interval: 30
      extra-height-up: false
      extra-height-down: false
      entity-matcher:
        - 'typeof:mob'

```

Open the `optimizations.yml` file and copy/paste/save the following:

```# Allows you to toggle specific optimizations that don't have full vanilla parity.
# These settings will only take effect after server restarts.

# Prevents many different lagspikes caused by loading chunks synchronously.
# This for example causes maps to only update loaded chunks, which depending on the viewdistance can be a smaller radius than vanilla.
reduce-sync-loads: true
# Can significantly reduce the time spent on chunk iteration by caching ticking chunks every second.
# This is especially useful for servers with a high playercount and / or viewdistance.
# Note: The list of ticking chunks is only updated every second, rather than every tick (but that is very unlikely to matter).
cache-ticking-chunks: true
# Can significantly reduce time spent on mobspawning, but isn't as accurate as vanilla on biome borders.
# This may cause mobs from another biome to spawn a few blocks across a biome border (this does not affect structure spawning!).
fast-biome-lookups: true
# Fluid random ticks, like lava spreading fire, are run twice each game tick.
# Enabling this will cancel the 'duplicate' second fluid tick, but this may cause slight behavior changes.
cancel-duplicate-fluid-ticks: false
```

Save and close the file.  Then restart your server.

---

<a id="legacy-c4-how-to-update-a-server"></a>

## Original page: (C4) How To Update a Server

If you are using a hosting service such as [BisectHosting](https://www.bisecthosting.com/gamerpotion) then chances are that your server will be automatically updated. It is recommended to use BisectHosting as your main server solution. If you havent already done so, go to - https://www.bisecthosting.com/gamerpotion and then select your plan, making sure to use the code 'gamerpotion' to get 25% off.

Always make sure to update your modpack to the version of the server you are running.

Note: If your server hosting service has updated your server files automatically and you want to carry on playing an older version of the pack, simply raise a ticket with your server host's customer service team to downgrade your files. Always check with your server hosts first.

***

If you are uploading your own files to a server or hosting yourself or running a local server then use the following steps below to update it.

Obtain the latest server pack from - https://www.curseforge.com/minecraft/modpacks/darkrpg/files (this will be a 200+ mb file)

First `Delete` the following folders from the existing server, then `Copy` the following folders from the serverpack into your existing server folder:-

`config`

`mods`

(make sure to delete these folders from your previous server folder or old outdated mods will get left over)

You can now restart the server. Make sure to run the same version of the modpack as the latest serverpack files.

If upgrading from versions for example 1.19.2 to 1.19.3 then the Fabric version may change. In this case overwrite all the files form the serverpack file onto your existing server.

---

<a id="legacy-d-how-to-play"></a>

## Original page: (D) How To Play

There are many ways to play the DarkRPG modpack.

Depending on your playstyle you may wish to do the following:-

- Questing - ideal for new players (press L and click on the book icon) (build a vanilla crafting table to start your first quest)
- Casino (press L and click on the scroll icon to see how to play the casino games)
- Build
- Explore Biomes
- Hunt bosses for better loot.
- You can also check out the online MMO section and play on the official DarkRPG server with your friends.
- Technical aspects - aim to get Mythic Metals items, Amethyst Imbuement and magic items

Check out the additional pages on this wiki for more information such as commands, joining a server and other useful things you can do in the game.


***
The difficulty options when creating a new game are as follows:-

Peaceful = Fairy Cakes

Easy = Novice

Normal = Heroic

Hard = Legendary

Hardcore = Insanity

---

<a id="legacy-e1-questing"></a>

## Original page: (E1) Questing

Questing is a large part of the DarkRPG experience.

You can now get item rewards from doing quests. This was a much needed improvement compared to the vanilla game that only shows advancements but doesn't reward you with anything.

The Questing mod used in this pack is called DarkQuesting (made by the same team who made DarkRPG)
For more info on this mod go here - https://www.curseforge.com/minecraft/mc-mods/darkquesting-a-quest-mod

While in game, press the L key and go into the normal Book icon. This will show the DarkQuesting quests. Simply hover over each icon to see what you have to do.  New players should build a vanilla crafting table to start the quests.

You can also access the questing menu by pressing ESC to go to the game menu, then click on the Quests button.

---

<a id="legacy-e2-casino"></a>

## Original page: (E2) Casino

The casino is a great way for you to get rare item rewards and increase your item collection.

Simply press the L key, click on the Book icon, then click into the Casino line to view the different games you can play:-

(Note: make sure your inventory is fully empty as the item rewards can quickly fill up your inventory space. It is recommended to have chests/shulker boxes nearby to deposit items)

- Convert Rotten Flesh (dropped from zombies) into Diamonds. Stand on a Crafting table and alternate rotten flesh from your main hand to your offhand (press F) and receive diamonds. It will cost you 9 Rotten Flesh for 1 Diamond.

- Creeper Casino. Stand on a Diamond Block, then alternate diamonds from your main hand to offhand (press F) to get the items into your inventory. Cost is 5 Diamonds a turn. For a full list of rare items check out the DarkQuesting mod page - https://www.curseforge.com/minecraft/mc-mods/darkquesting-a-quest-mod

- XP Casino - Stand on a Diamond block, then alternate a diamond sword from main hand to offhand (press F) to spend 5 XP Levels to spin the XP Wheel. For a full list of items check out the XPCasino mod page - https://www.curseforge.com/minecraft/mc-mods/xpcasino

(Note: All casino advancements are repeatable, which means you wont get an advancement for completing them)

---

<a id="legacy-f-magic"></a>

## Original page: (F) Magic

These are the primary magic mods included in DarkRPG:-

***

Amethyst Imbuement - https://www.curseforge.com/minecraft/mc-mods/amethyst-imbuement

***

Archon - https://www.curseforge.com/minecraft/mc-mods/archon  (currently unavailable)

***

Wizards - https://www.curseforge.com/minecraft/mc-mods/wizards

***

Paladins & Priests - https://www.curseforge.com/minecraft/mc-mods/paladins-and-priests

---

<a id="legacy-g-origins"></a>

## Original page: (G) Origins

Origins are a great way to get different perks in the game by choosing different races.

When you first load into a singleplayer or multiplayer worlds you will have to choose your origin.

You can then use an Orb of Origin (craftable) to change your origins during your gameplay.

***

Origins Mods:

* https://www.curseforge.com/minecraft/mc-mods/origins

* https://www.curseforge.com/minecraft/mc-mods/extra-origins

* https://www.curseforge.com/minecraft/mc-mods/origins-classes

* https://www.curseforge.com/minecraft/mc-mods/rpg-origins

* https://www.curseforge.com/minecraft/mc-mods/digs-dnd-origins

* https://www.curseforge.com/minecraft/mc-mods/air-chidori-origin

* https://www.curseforge.com/minecraft/mc-mods/land-chidori-origin-origins-addon

* https://www.curseforge.com/minecraft/mc-mods/aqua-chidori-origin-origins-addon

* https://www.curseforge.com/minecraft/mc-mods/dark-chidori-origin-origins-addon

***

Origins Datapacks (these are all obtained in the datapacks section from the [Origins](https://discord.gg/VdGgwXwWNa) & [Origins Oasis](https://discord.gg/3spdY5TXyF) Discord channels

* Dolphling

* Kitsune

* Warden Hunter

* Wooly

*This list may change in future releases*

***

These additional mods are also installed to help you on your Origin journey:-

https://www.curseforge.com/minecraft/mc-mods/darktides-breathe-underwater

---

<a id="legacy-h-bosses"></a>

## Original page: (H) Bosses

As well as the vanilla bosses, you can now fight new bosses in the game.


***


Below is a list of mods that contain custom bosses:-

https://www.curseforge.com/minecraft/mc-mods/mariums-soulslike-weaponry

https://www.curseforge.com/minecraft/mc-mods/the-graveyard-fabric

https://www.curseforge.com/minecraft/mc-mods/bosses-of-mass-destruction

https://www.curseforge.com/minecraft/mc-mods/spellblade-next


***

---

<a id="legacy-i-rtp-flight-travel"></a>

## Original page: (I) RTP, Flight, Travel

There are various ways to travel around the world

***

**Fast Travel**

Waystones - Use waystones to travel from one location to another. If playing online, you can use waystones to teleport to your friends (similar to tpa) - https://www.curseforge.com/minecraft/mc-mods/fabric-waystones

Random Teleport - Use the command `/trigger darkrtp` to teleport randomly - https://www.curseforge.com/minecraft/mc-mods/darkrtp-rtp-random-teleport

***

**Spawn**

You can teleport to your spawn location using the command `/trigger darkspawn`

The spawn teleport location has been set to `10 100 10`. You can change this to any value by editing the `darkspawntick.mcfunction` file found in the datapack which can be obtained from the Official [Discord](https://discord.gg/uCPfPBvsRJ) Channel's #files section

Check out https://github.com/gamerpotion/DarkRPG/wiki/(Z)-A-Good-Text-Editor for more information on editing files

***

**Flight**

Jetpack - Equip a Diamond Shovel in offhand and use the command `/trigger flight` to start levitating. Once slow falling effect has run out, you can repeat the command - https://www.curseforge.com/minecraft/mc-mods/darkflight-simple-jetpack

Aircraft - You can now craft various aircrafts and fly them to your locations - https://www.curseforge.com/minecraft/mc-mods/immersive-aircraft

***

You can use the vanilla Elytra to fly around the world accompanied by the spell from the magic mod wands

You can also select the Elytran or Air Chidori Origin to start your game with an Elytra - https://www.curseforge.com/minecraft/mc-mods/origins

---

<a id="legacy-j1-claims"></a>

## Original page: (J1) Claims

DarkRPG uses the Open Parties and Claims (OPAC) mod for claiming land in versions 1.19.2+ which can be useful on servers to protect your area from other players. For the newly added party and guild system check out this page - https://github.com/gamerpotion/DarkRPG/wiki/(J2)-Party-and-Guild-System

Mod page- https://www.curseforge.com/minecraft/mc-mods/open-parties-and-claims

OPAC is integrated with:-

Xaero's Minimap - https://www.curseforge.com/minecraft/mc-mods/xaeros-minimap

Xaero's World Map - https://www.curseforge.com/minecraft/mc-mods/xaeros-world-map

To make a claim simply press `M` to open the world map and Right-Click on the map, then click on `Claim Selected`. You can also drag while right-clicking to select multiple squares (chunks). Once claimed it will show up on your minimap and world map.  You can also claim using the `'` key to open the OPAC menu screen.

To un-claim, just reverse the process. Open your world map, right click on your claimed square and click on `Unclaim Selected`.

You can also use Commands to claim, unclaim, form a party and enter admin-mode. Below are some useful commands, however most are viewable by just using the commands `/openpac-claims` and `/openpac-parties`

`/openpac-claims` = start using claims commands (_about, admin-mode, claim, forceload, non-ally-mode, server, server-claim-mode, sub-claim, unclaim, unforceload_)

`/openpac-parties` = start using party commands (_about, create, join_)

`/openpac-claims claim` = claim chunk

`/openpac-claims unclaim` = unclaim chunk

`/openpac-claims admin-mode` = enter admin mode to override claims

`/openpac-claims server-claim-mode` = enter server claim mode (make sure spawn protection is turned to 0 in your server's settings file)

`/openpac` = use to see other config options (_expires-claims-config, player-config, server-claims-config, wilderness-config_)

`/opm` - shortcut for party chat (_type message after using this command to chat in the party_)

Remember you can also use the `'` key to open up the config screen to edit your config options for parties & claims

Server Users:  Config files and location

Server users can edit the config file which are stored inside the config and world folder
`Root > config`
`Root > world > serverconfig`

Inside the config folder you will find:-

`openpartiesandclaims-server.toml` = Edit this file to enable/disable various options for your parties & claims

Inside the serverconfig folder you will find the following files:-

`openpartiesandclaims-default-player-config.toml`

`openpartiesandclaims-expired-claim-config.toml`

`openpartiesandclaims-server-claim-config.toml`

`openpartiesandclaims-wilderness-config.toml`

An example of the `openpartiesandclaims-server.toml` which is used on the Official DarkRPG server is shown below

(refer to https://github.com/gamerpotion/DarkRPG/wiki/(Z)-A-Good-Text-Editor before editing this file)

```

[serverConfig]
	#The default language used for server-side localization for players that don't have the mod installed.
	defaultLanguage = "en_us"
	#How often to auto-save modified data, e.g. parties, claims, player configs (in minutes).
	#Range: > 1
	autosaveInterval = 10
	#How many sub-configs (sub-claims) can each player create.
	#Range: 0 ~ 1024
	playerSubConfigLimit = 64
	#A list of options in the player config that individual players can reconfigure. If an option is in neither of the configurable option lists,
	#then the value in the default player config is used across the server. Check the default player config .toml file for the option names.
	playerConfigurablePlayerConfigOptions = ["claims.protectClaimedChunks", "claims.forceload.enabled", "claims.name", "claims.color", "claims.protection.fromParty", "claims.protection.fromAllyParties", "claims.protection.buttonsFromProjectiles", "claims.protection.targetsFromProjectiles", "claims.protection.platesFromPlayers", "claims.protection.platesFromMobs", "claims.protection.platesFromOther", "claims.protection.tripwireFromPlayers", "claims.protection.tripwireFromMobs", "claims.protection.tripwireFromOther", "claims.protection.cropTrample", "claims.protection.playerLightning", "claims.protection.fromFrostWalking", "claims.protection.entitiesFromPlayers", "claims.protection.entitiesFromMobs", "claims.protection.entitiesFromOther", "claims.protection.entitiesRedirect", "claims.protection.entitiesFromExplosions", "claims.protection.entitiesFromFire", "claims.protection.netherPortalsPlayers", "claims.protection.netherPortalsMobs", "claims.protection.netherPortalsOther", "claims.protection.fluidBarrier", "claims.protection.dispenserBarrier", "claims.protection.pistonBarrier", "claims.protection.itemTossPlayers", "claims.protection.itemTossMobs", "claims.protection.itemTossOther", "claims.protection.itemTossRedirect", "claims.protection.mobLoot", "claims.protection.playerDeathLoot", "claims.protection.itemPickupPlayers", "claims.protection.itemPickupMobs", "claims.protection.itemPickupRedirect", "claims.protection.xpPickup", "claims.protection.raids", "claims.protection.naturalSpawnHostile", "claims.protection.naturalSpawnFriendly", "claims.protection.spawnersHostile", "claims.protection.spawnersFriendly", "parties.name", "parties.shareLocationWithParty", "parties.shareLocationWithMutualAllyParties", "parties.receiveLocationsFromParty", "parties.receiveLocationsFromMutualAllyParties", "claims.protection.exceptionGroups.block.interact.Controls", "claims.protection.exceptionGroups.block.interact.Doors", "claims.protection.exceptionGroups.block.interact.Chests", "claims.protection.exceptionGroups.block.interact.Barrels", "claims.protection.exceptionGroups.block.interact.Ender_Chests", "claims.protection.exceptionGroups.block.interact.Shulker_Boxes", "claims.protection.exceptionGroups.block.interact.Furnaces", "claims.protection.exceptionGroups.block.interact.Hoppers", "claims.protection.exceptionGroups.block.interact.Dispenser-like", "claims.protection.exceptionGroups.block.interact.Anvils", "claims.protection.exceptionGroups.block.interact.Beds", "claims.protection.exceptionGroups.block.interact.Beacons", "claims.protection.exceptionGroups.block.interact.Enchanting_Tables", "claims.protection.exceptionGroups.block.break.Crops", "claims.protection.exceptionGroups.entity.interact.Traders", "claims.protection.exceptionGroups.entity.handInteract.Item_Frames", "claims.protection.exceptionGroups.entity.interact.Armor_Stands", "claims.protection.exceptionGroups.entity.break.Livestock", "claims.protection.exceptionGroups.entity.blockAccess.Villagers", "claims.protection.exceptionGroups.entity.entityAccess.Zombies", "claims.protection.exceptionGroups.entity.droppedItemAccess.Villagers", "claims.protection.exceptionGroups.entity.droppedItemAccess.Piglins", "claims.protection.exceptionGroups.entity.droppedItemAccess.Foxes", "claims.protection.exceptionGroups.item.interact.Books", "claims.protection.exceptionGroups.entity.barrier.Ender_Pearls", "/*remove comment to enable*/claims.protection.exceptionGroups.entity.barrier.Players"]
	#A list of additional options in the player config that OPs can reconfigure for players.
	#This is meant for options that should be configured per player but not by the players.
	#If an option is in neither of the configurable option lists, then the value in the default player config is used across the server.
	#Check the default player config .toml file for the option names.
	opConfigurablePlayerConfigOptions = ["claims.bonusChunkClaims", "claims.bonusChunkForceloads"]

	[serverConfig.parties]
		#Whether the parties part of this mod is enabled.
		enabled = true
		#The maximum number of members in a party. Existing members are not removed if the limit is reduced.
		#Range: > 1
		maxPartyMembers = 64
		#The maximum number of allies for a party. Existing allies are not removed if the limit is reduced.
		#Range: > 0
		maxPartyAllies = 64
		#The maximum number of invites to a party. Existing invites are not removed if the limit is reduced.
		#Range: > 1
		maxPartyInvites = 16
		#For how long a party (members) can stay completely inactive on the server until it is deleted (in hours). This improves performance for servers running for years.
		#Range: > 1
		partyExpirationTime = 168
		#How often to check for expired parties in order to remove them (in minutes). The interval is effectively rounded up to a multiple of 10 minutes.
		#Range: > 10
		partyExpirationCheckInterval = 360

	[serverConfig.claims]
		#Whether the claims part of this mod is enabled.
		enabled = true
		#For how long a player can stay completely inactive on the server until their claims are expired (in hours). This improves performance for servers running for years.
		#Range: > 1
		playerClaimsExpirationTime = 760
		#How often to check for expired player chunk claims in order to remove them (in minutes). The interval is effectively rounded up to a multiple of 10 minutes.
		#Range: > 10
		playerClaimsExpirationCheckInterval = 360
		#Whether to convert expired player chunk claims to "expired claims" instead of completely freeing them. This shouldn't be too bad for performance because it still reduces the number of unique claims.
		playerClaimsConvertExpiredClaims = true
		#The maximum number of chunks that a player can claim. Additional claims can be configured in the player config.
		#This value can be overridden with a FTB Ranks permission.
		#Range: > 0
		maxPlayerClaims = 64
		#The maximum number of claimed chunks that a player can forceload. Additional forceloads can be configured in the player config.
		#This value can be overridden with a FTB Ranks permission.
		#Range: > 0
		maxPlayerClaimForceloads = 0
		#The FTB Ranks permission that should override the default "maxPlayerClaims" value. Set it to an empty string to never check permissions.
		maxPlayerClaimsFTBPermission = "xaero.pac_max_claims"
		#The FTB Ranks permission that should override the default "maxPlayerClaimForceloads" value. Set it to an empty string to never check permissions.
		#The permission override only takes effect after the player logs in at least once after a server (re)launch, so it is recommended to keep all permission-based forceload limits equal to or greater than "maxPlayerClaimForceloads".
		maxPlayerClaimForceloadsFTBPermission = "xaero.pac_max_forceloads"
		#The FTB Ranks permission that gives non-OP players the ability to make server claims and enable server claim mode.
		serverClaimFTBPermission = "xaero.pac_server_claims"
		#The FTB Ranks permission that gives non-OP players the ability to enable claim admin mode.
		adminModeFTBPermission = "xaero.pac_admin_mode"
		#The maximum distance on the X or Z axis (forming a square) that a chunk can be claimed at by a player.
		#Range: > 0
		maxClaimDistance = 2
		#The type of the list defined in "claimableDimensionsList". ONLY - include only the listed dimensions. ALL_BUT - include all but the listed dimensions.
		#Allowed Values: ONLY, ALL_BUT
		claimableDimensionsListType = "ONLY"
		#Dimensions to include/exclude from being claimable, depending on the list type in "claimableDimensionsListType".
		#For example ["minecraft:overworld", "minecraft:the_nether"].
		#By default the list is empty and of type ALL_BUT, meaning that all dimensions are claimable.
		claimableDimensionsList = ["minecraft:overworld", "minecraft:the_nether"]
		#Whether to allow existing player claims to stay active in unclaimable dimensions which were previously claimable.
		allowExistingClaimsInUnclaimableDimensions = false
		#Whether to allow existing player forceloads to stay active in unclaimable dimensions which were previously claimable. Only relevant if existing claims are allowed.
		allowExistingForceloadsInUnclaimableDimensions = false
		#Whether to synchronize world chunk claims to the game clients. Enables client-side mods to access the claims data, e.g. to display it on a map.
		#ALL - all claims are synced. OWNED_ONLY - only the claims that the client player owns and server claims are synced. NOT_SYNCED - claims are not synced.
		#Allowed Values: NOT_SYNCED, OWNED_ONLY, ALL
		claimsSynchronization = "ALL"

		[serverConfig.claims.protection]
			#The type of the list defined in "friendlyChunkProtectedEntityList". ONLY - include only the listed entities. ALL_BUT - include all but the listed entities.
			#Allowed Values: ONLY, ALL_BUT
			friendlyChunkProtectedEntityListType = "ALL_BUT"
			#Friendly entities to fully include/exclude in chunk protection, depending on the list type in "friendlyChunkProtectedEntityListType". Supports entity type tags.
			#Supports patterns with special characters *, (, ) and |, where * matches anything, ( ) are used for grouping and | means OR.
			#For example ["*:villager", "minecraft:m(ule|ooshroom)", "#minecraft:axolotl_hunt_targets"].
			#By default the list is empty with the type set to ALL_BUT, which means that all friendly entities are included.
			friendlyChunkProtectedEntityList = ["minecraft:boat", "minecraft:chest_boat", "immersive_aircraft:*"]
			#The type of the list defined in "hostileChunkProtectedEntityList". ONLY - include only the listed entities. ALL_BUT - include all but the listed entities.
			#Allowed Values: ONLY, ALL_BUT
			hostileChunkProtectedEntityListType = "ONLY"
			#Hostile entities to fully include/exclude in chunk protection, depending on the list type in "hostileChunkProtectedEntityListType". Supports entity type tags.
			#Supports patterns with special characters *, (, ) and |, where * matches anything, ( ) are used for grouping and | means OR.
			#For example ["minecraft:(|wither_)skeleton", "minecraft:zombie(_villager|)", "#minecraft:raiders"]
			hostileChunkProtectedEntityList = []
			#No longer a working option. Please transfer anything you still have here to "forcedBlockProtectionExceptionList" or "blockProtectionOptionalExceptionGroups",
			#but keep in mind that those options work differently and please read their comments.
			#This option will be completely removed on the full release of the mod.
			blockProtectionExceptionList = []
			#No longer a working option. Please transfer anything you still have here to "forcedEntityProtectionExceptionList" or "entityProtectionOptionalExceptionGroups",
			#but keep in mind that those options work differently and please read their comments.
			#This option will be completely removed on the full release of the mod.
			entityProtectionExceptionList = []
			#No longer a working option. Please transfer anything you still have here to "forcedEntityClaimBarrierList" or "entityClaimBarrierOptionalGroups",
			#but keep in mind that those options work differently and please read their comments.
			#This option will be completely removed on the full release of the mod.
			entityClaimBarrierList = []
			#Blocks to partially exclude from chunk protection. Supports block tags.
			#Just a block/tag ID in the list, e.g. "minecraft:lever" allows block interaction across the server if the item in the used hand isn't blocking it.
			#Prefix "hand$" is the same as no prefix but enforces an empty hand requirement in protected chunks. Prefix "break$" allows breaking the block(s).
			#Prefix "anything$" is the same as no prefix but allows interaction with any item held in the hand. Please make sure that no item does anything bad when used at a block with such an exception.
			#Add the same block/tag multiple times to use multiple prefixes. Supports patterns with special characters *, (, ) and |, where * matches anything, ( ) are used for grouping and | means OR.
			#For example ["minecraft:lever", "minecraft:*_button", "break$minecraft:*_button", "break$minecraft:(*_|)sand"]
			forcedBlockProtectionExceptionList = ["minecraft:crafting_table", "waystones:*", "#minecraft:signs", "anything$adorn:trading_station", "#c:workbenches", "lootr:*", "#minecraft:doors"]
			#Custom groups of blocks that a player/claim config should be able to make protection exceptions for. Each group can consist of multiple blocks and block tags.
			#A group without a prefix creates a player config option for the right-click interaction with the group blocks. The format for a block group is <group ID>{<blocks/tags/wildcards separated by ,>}.
			#The group ID should consist of at most 32 characters that are letters A-Z, numbers 0-9 or the - and _ characters, e.g. "ePiC-DIRT35{minecraft:dirt, minecraft:grass_block, minecraft:(oak|spruce)_*}".
			#A group can be prefixed with "hand$" to create an option for the right-click interaction with an enforced empty hand requirement or "break$" for breaking the group blocks.
			#Moreover, prefix "anything$" creates an option for the right-click interaction with any item held in the hand, not just allowed items. Please make sure that no item does anything
			#bad when used at a block with such an exception.
			#The player config options created for the groups, like regular options, must be added in the "playerConfigurablePlayerConfigOptions" list for players to have access to them.
			#The exact paths of the added options can be found in the default player config file after you start the server.
			#Supports patterns with special characters *, (, ) and |, where * matches anything, ( ) are used for grouping and | means OR.
			blockProtectionOptionalExceptionGroups = ["Controls{minecraft:lever, #minecraft:buttons}", "Doors{#minecraft:doors, #minecraft:fence_gates, #forge:fence_gates, #minecraft:trapdoors}", "Chests{minecraft:chest, minecraft:trapped_chest, #forge:chests/wooden}", "Barrels{minecraft:barrel, #forge:barrels}", "Ender_Chests{minecraft:ender_chest, #forge:chests/ender}", "Shulker_Boxes{#minecraft:shulker_boxes}", "Furnaces{minecraft:furnace, minecraft:blast_furnace, minecraft:smoker}", "Hoppers{minecraft:hopper}", "Dispenser-like{minecraft:dispenser, minecraft:dropper}", "Anvils{#minecraft:anvil}", "Beds{#minecraft:beds}", "Beacons{minecraft:beacon}", "Enchanting_Tables{minecraft:enchanting_table}", "break$Crops{#minecraft:crops}"]
			#Entities to partially exclude from chunk protection. Supports entity type tags.
			#Just an entity/tag ID in the list, e.g. "minecraft:horse" allows entity interaction across the server if the item in the used hand isn't blocking it.
			#Prefix "hand$" is the same as no prefix but enforces an empty hand requirement in protected chunks. Prefix "break$" allows killing the entities across the server.
			#Prefix "anything$" is the same as no prefix but allows interaction with any item held in the hand. Please make sure that no item does anything bad when used at an entity with such an exception.
			#Add the same entity/tag multiple times to use multiple prefixes. Supports patterns with special characters *, (, ) and |, where * matches anything, ( ) are used for grouping and | means OR.
			#For example ["minecraft:villager", "break$minecraft:villager", "break$minecraft:(trader_|)llama"]
			forcedEntityProtectionExceptionList = ["minecraft:minecart"]
			#Custom groups of entities that a player/claim config should be able to make protection exceptions for. Each group can consist of multiple entities and entity tags.
			#A group without a prefix creates a player config option for the right-click interaction with the group entities. The format for an entity group is <group ID>{<entities/tags/wildcards separated by ,>}.
			#The group ID should consist of at most 32 characters that are letters A-Z, numbers 0-9 or the - and _ characters, e.g. "ePiC-GUYS98{minecraft:pig, minecraft:c(ow|at), #minecraft:beehive_inhabitors}".
			#A group can be prefixed with "hand$" to create an option for the right-click interaction with an enforced empty hand requirement or "break$" for destroying the group entities.
			#Moreover, prefix "anything$" creates an option for the right-click interaction with any item held in the hand, not just allowed items. Please make sure that no item does anything
			#bad when used at an entity with such an exception.
			#The player config options created for the groups, like regular options, must be added in the "playerConfigurablePlayerConfigOptions" list for players to have access to them.
			#The exact paths of the added options can be found in the default player config file after you start the server.
			#Supports patterns with special characters *, (, ) and |, where * matches anything, ( ) are used for grouping and | means OR.
			entityProtectionOptionalExceptionGroups = ["Traders{minecraft:villager, minecraft:wandering_trader}", "hand$Item_Frames{minecraft:item_frame}", "break$Livestock{minecraft:cow, minecraft:mooshroom, minecraft:sheep, minecraft:chicken, minecraft:pig, minecraft:rabbit, minecraft:goat}", "Armor_Stands{minecraft:armor_stand}"]
			#Entities that are prevented from entering the claim. Supports entity type tags. An entity/tag ID in the list, e.g. "minecraft:falling_block" prevents the entities from entering.
			#Supports patterns with special characters *, (, ) and |, where * matches anything, ( ) are used for grouping and | means OR. For example: "minecraft:zombie(_villager|)".
			forcedEntityClaimBarrierList = ["minecraft:falling_block", "supplementaries:slingshot_projectile"]
			#Custom groups of entities that a player/claim config should be able to enable a barrier for. Each group can consist of multiple entities and entity tags.
			#Each group creates a player config option for controlling the entity barrier. The format for a entity group is <group ID>{<entities/tags/wildcards separated by ,>}.
			#The group ID should consist of at most 32 characters that are letters A-Z, numbers 0-9 or the - and _ characters, e.g. "ePiC-GUYS98{#minecraft:raiders, minecraft:zombie(_villager|)}".
			#The player config options created for the groups, like regular options, must be added in the "playerConfigurablePlayerConfigOptions" list for players to have access to them.
			#The exact paths of the added options can be found in the default player config file after you start the server.
			#Supports patterns with special characters *, (, ) and |, where * matches anything, ( ) are used for grouping and | means OR.
			entityClaimBarrierOptionalGroups = ["Players{minecraft:player}", "Ender_Pearls{minecraft:ender_pearl}"]
			#Entities that can bypass all block protection. Supports entity type tags.
			#Supports patterns with special characters *, (, ) and |, where * matches anything, ( ) are used for grouping and | means OR.
			#For example ["minecraft:(v|p)illager", "minecraft:*illager", "#minecraft:raiders"]
			entitiesAllowedToGrief = ["minecraft:sheep"]
			#Entities that can bypass all protection of other entities. Supports entity type tags.
			#Supports patterns with special characters *, (, ) and |, where * matches anything, ( ) are used for grouping and | means OR.
			#For example ["minecraft:(v|p)illager", "minecraft:*illager", "#minecraft:raiders"]
			entitiesAllowedToGriefEntities = []
			#Entities that can bypass all dropped item protection. Supports entity type tags.
			#Supports patterns with special characters *, (, ) and |, where * matches anything, ( ) are used for grouping and | means OR.
			#For example ["minecraft:(v|p)illager", "minecraft:*illager", "#minecraft:raiders"]
			entitiesAllowedToGriefDroppedItems = []
			#(Forge-only option) Mobs that can grief entities/items but not blocks. This list is used when overriding the vanilla "mob griefing" game rule value.
			#By default, the mod assumes that any "mob griefing" game rule check is meant for block protection.
			#This means that the "Protect Blocks From Mobs" option might cause entity or item protection, if that's what the mob is trying to affect.
			#By adding a mob to this list, you're removing the block protection check for it during the "mob griefing" game rule check.
			#Supports entity type tags. Supports patterns with special characters *, (, ) and |, where * matches anything, ( ) are used for grouping and | means OR.
			#For example ["minecraft:*illager", "minecraft:(v|p)illager", "#minecraft:raiders"]
			nonBlockGriefingMobs = []
			#(Forge-only option) Mobs that can grief entities in ways other than attacking them, e.g. how evokers can change the color of sheep. This list is used when overriding the vanilla "mob griefing" game rule value.
			#By default, the mod assumes that any "mob griefing" game rule check is meant for block protection only. Add a mob to this list if you want the entity protection option to be checked as well when the rule is checked.
			#Check out the "nonBlockGriefingMobs" option if you want to also remove the default block protection check for the mob.
			#Supports entity type tags. Supports patterns with special characters *, (, ) and |, where * matches anything, ( ) are used for grouping and | means OR.
			#For example ["minecraft:(v|p)illager", "minecraft:*illager", "#minecraft:raiders"]
			entityGriefingMobs = []
			#(Forge-only option) Mobs that can grief dropped items. This list is used when overriding the vanilla "mob griefing" game rule value.
			#By default, the mod assumes that any "mob griefing" game rule check is meant for block protection only. Add a mob to this list if you want the item pickup protection option to be checked as well when the rule is checked.
			#This mod should detect most mobs picking up items by default, but if it doesn't already detect a specific mob, this option might help.
			#Check out the "nonBlockGriefingMobs" option if you want to also remove the default block protection check for the mob.
			#Supports patterns with special characters *, (, ) and |, where * matches anything, ( ) are used for grouping and | means OR.
			#For example ["minecraft:(v|p)illager", "minecraft:*illager", "#minecraft:raiders"]
			droppedItemGriefingMobs = []
			#Custom groups of entities that a player/claim config should be able to make block access exceptions for (e.g. letting sheep eat grass or endermen take blocks). Each group can consist of multiple entities and entity tags.
			#The format for an entity group is <group ID>{<entities/tags/wildcards separated by ,>}.
			#The group ID should consist of at most 32 characters that are letters A-Z, numbers 0-9 or the - and _ characters, e.g. "ePiC-GUYS98{minecraft:pig, minecraft:c(ow|at), #minecraft:beehive_inhabitors}".
			#The player config options created for the groups, like regular options, must be added in the "playerConfigurablePlayerConfigOptions" list for players to have access to them.
			#The exact paths of the added options can be found in the default player config file after you start the server.
			#Supports patterns with special characters *, (, ) and |, where * matches anything, ( ) are used for grouping and | means OR.
			blockAccessEntityGroups = ["Villagers{minecraft:villager}"]
			#Custom groups of entities that a player/claim config should be able to make entity access exceptions for (e.g. letting zombies kill things).
			#The groups should consist of entities that are the ones accessing other entities. The groups should not contain entities that are being accessed. Check out the "entityProtectionOptionalExceptionGroups" option for that.
			#Each group can consist of multiple entities and entity tags. The format for an entity group is <group ID>{<entities/tags/wildcards separated by ,>}.
			#The group ID should consist of at most 32 characters that are letters A-Z, numbers 0-9 or the - and _ characters, e.g. "ePiC-GUYS98{minecraft:pig, minecraft:c(ow|at), #minecraft:beehive_inhabitors}".
			#The player config options created for the groups, like regular options, must be added in the "playerConfigurablePlayerConfigOptions" list for players to have access to them.
			#The exact paths of the added options can be found in the default player config file after you start the server.
			#Supports patterns with special characters *, (, ) and |, where * matches anything, ( ) are used for grouping and | means OR.
			entityAccessEntityGroups = ["Zombies{minecraft:zombie, minecraft:zombie_villager, minecraft:husk, minecraft:drowned}"]
			#Custom groups of entities that a player/claim config should be able to make dropped item access exceptions for (e.g. letting piglins pick up gold).
			#The groups should consist of entities that are the ones trying to pick up items, not consist of specific items.
			#Each group can consist of multiple entities and entity tags. The format for an entity group is <group ID>{<entities/tags/wildcards separated by ,>}.
			#The group ID should consist of at most 32 characters that are letters A-Z, numbers 0-9 or the - and _ characters, e.g. "ePiC-GUYS98{minecraft:pig, minecraft:c(ow|at), #minecraft:beehive_inhabitors}".
			#The player config options created for the groups, like regular options, must be added in the "playerConfigurablePlayerConfigOptions" list for players to have access to them.
			#The exact paths of the added options can be found in the default player config file after you start the server.
			#Supports patterns with special characters *, (, ) and |, where * matches anything, ( ) are used for grouping and | means OR.
			droppedItemAccessEntityGroups = ["Villagers{minecraft:villager}", "Piglins{minecraft:piglin}", "Foxes{minecraft:fox}"]
			#A list of fake players (UUIDs or names) that shouldn't be affected by any chunk claim protection if they try to access a chunk with building protection compatible with
			#the chunk that the fake player's origin block is positioned in, e.g. claims with the same owner and block protection option values.
			#This works great for fake players that are bound to the position of a specific placed block (origin block). Moreover, the mod supports fake players placed at a block
			#next to the origin block, even if that means entering another chunk, e.g. in the case of the Integrated Tunnels mod, or if the origin block is touching the target block.
			#The mod will try all positions next to the target block and the fake player as the possible position of the fake player origin block.
			#This will always protect the target block if it or the fake player touch a claim with incompatible build protection. Avoid building on such claim edges.
			#However, some fake players' origin blocks can be nowhere near the fake player or the target block, e.g. in the case of the Create mod, or there might be no origin block at all,
			#e.g. NPCs that can move around. In this case, the mods that use such fake players require explicit support to be implemented. Although they might also sometimes
			#be supported by default, if the fake players use UUIDs of actual players.
			#Explicit support exists for the Create mod (requires an extension on Fabric) and you are not required to add anything to this list.
			#Make sure to always test that claim edges are protected from outside interaction by fake players that you add to this list.
			#Wondering where to get the UUIDs or usernames of specific fake players? You can check the source code of the mods that use them or politely ask the mod authors.
			#For example ["41C82C87-7AfB-4024-BB57-13D2C99CAE77", "FakePlayerName"]
			staticFakePlayers = ["[IntegratedTunnels]"]
			#A list of Java classes of fake players that should be excluded from claim protection exceptions given to fake players with the "staticFakePlayers" option
			#or built-in fake player support, like in the case of Create mod deployers.
			#This option is meant for fake players similar to ComputerCraft's turtles, which take the UUID of the player that places them. It becomes a problem when a turtle takes
			#the UUID of a fake player from "staticFakePlayers" or a deployer because the turtle then gets the same privileges without actually being stationary itself nor a deployer.
			#Adding classes here should not break support of fake players that take the UUID of their owner. It simply takes away privileges which aren't meant for them.
			#For example ["dan200.computercraft.shared.turtle.core.TurtlePlayer"]
			staticFakePlayerClassExceptions = ["dan200.computercraft.shared.turtle.core.TurtlePlayer"]
			#By default, right-click use of some items is allowed in protected chunks, e.g. swords, pickaxes, bows, shield, tridents, splash potions, to let the players protect themselves or interact with some blocks/entities.
			#To remove such exceptions for specific items, add them to this list. This list applies to both using an item at air and using it at a block/entity. Supports item tags.
			#Supports patterns with special characters *, (, ) and |, where * matches anything, ( ) are used for grouping and | means OR.
			#For example ["minecraft:trident", "minecraft:shield", "minecraft:(oak|spruce)_boat", "#minecraft:boats"]
			additionalBannedItemsList = ["supplementaries:slingshot"]
			#By default, most item right-click uses are disabled in protected chunks. To make an exception for a specific item, add it to this list. This option has a higher priority than "additionalBannedItemsList".
			#This list applies to both using an item at air and using it at a block/entity. Supports item tags. Supports patterns with special characters *, (, ) and |, where * matches anything, ( ) are used for grouping and | means OR.
			#For example ["minecraft:fishing_rod", "minecraft:ender_pearl", "minecraft:(red|green)_bed", "#minecraft:beds"]
			itemUseProtectionExceptionList = ["minecraft:diamond", "minecraft:experience_bottle", "origins:orb_of_origin", "minecraft:firework_rocket", "waystones:*", "pack_it_up:*", "*guide*", "things:things_almanac", "*book*", "a*tome", "arcanus:*", "immersive_aircraft:*"]
			#Custom groups of items that a player/claim config should be able to make protection exceptions for. Each group can consist of multiple items and item tags.
			#Each group creates a player config option for the right-click use of the group items. The format for an item group is <group ID>{<items/tags/wildcards separated by ,>}.
			#The group ID should consist of at most 32 characters that are letters A-Z, numbers 0-9 or the - and _ characters, e.g. "ePiC-stuff98{minecraft:(writable|written)_book, minecraft:*_book, #minecraft:compasses}".
			#The player config options created for the groups, like regular options, must be added in the "playerConfigurablePlayerConfigOptions" list for players to have access to them.
			#The exact paths of the added options can be found in the default player config file after you start the server.
			#Supports patterns with special characters *, (, ) and |, where * matches anything, ( ) are used for grouping and | means OR.
			itemUseProtectionOptionalExceptionGroups = ["Books{minecraft:written_book, minecraft:writable_book}", "Fishing_Rod{minecraft:fishing_rod}"]
			#Items that are completely banned from right-click usage on the server, claimed or not. This list applies to both using an item at air and using it at a block/entity. Supports item tags.
			#Supports patterns with special characters *, (, ) and |, where * matches anything, ( ) are used for grouping and | means OR.
			#For example ["minecraft:trident", "minecraft:shield", "minecraft:(oak|spruce)_boat", "#minecraft:boats"]
			completelyDisabledItemInteractions = []
			#Blocks that are completely banned from being interacted with on the server, claimed or not. Does not affect block breaking. Supports block tags.
			#Supports patterns with special characters *, (, ) and |, where * matches anything, ( ) are used for grouping and | means OR.
			#For example ["minecraft:dirt", "minecraft:*_table", "minecraft:(cartography|fletching)_table", "#minecraft:buttons"]
			completelyDisabledBlockInteractions = []
			#Entities that are completely banned from being interacted with on the server, claimed or not. Does not affect killing the entities. Supports entity tags.
			#Supports patterns with special characters *, (, ) and |, where * matches anything, ( ) are used for grouping and | means OR.
			#For example ["minecraft:(v|p)illager", "minecraft:*illager", "#minecraft:raiders"]
			completelyDisabledEntityInteractions = []
			#Whether to completely disable frost walking on the server. Use this if the regular frost walking protection doesn't work, since there is no game rule for it.
			completelyDisableFrostWalking = false


```

---

<a id="legacy-j2-party-and-guild-system"></a>

## Original page: (J2) Party and Guild System

As of version 7.6.5, the pack now features a party and guild system. A party is useful to play in small groups with your friends. A guild is useful to create larger groups and have your own guild hall where players can use a command to teleport to.

***
Party - For more information on how to create a party, check out the mod's wiki page - https://docs.terrarium.earth/docs/argonauts/parties/commands/management

***
Guild - For more information on how to create a guild and guild headquarters, check out the mod's wiki page - https://docs.terrarium.earth/docs/argonauts/guilds/commands/management

***
Note: you can still continue to use OPAC's internal party system.

---

<a id="legacy-k-useful-keybinds"></a>

## Original page: (K) Useful Keybinds

L - Open quest menu (advancement section)

C - Zoom

M - World Map

U - Waypoints

O - View Origin info

K - Skills menu

I - Emotes wheel

Right Shift - Open the Cosmetics menu (choose your cape, wings and more cosmetics)

---

<a id="legacy-z-a-good-text-editor"></a>

## Original page: (Z) A Good Text Editor

You may need to edit config files for certain mods and basic notepad just wont cut it. So you will need a good text editor to help you when changing certain configs.

Inside your config folder and sub-folders you may come across `*.json`, `*.json5`, `*.toml`, `*.cfg`, `*.txt`, `*.properties`, `*.conf`, `*.mcfunction`, `*.mcmeta` files

Below are recommendations of free applications that I would suggest you get when editing the config files.


***

Notepad++ - https://notepad-plus-plus.org/

(personal setting =  Language: Python(for TOML files),  Monokai style (style configurator)


***

Kate - https://kate-editor.org/en-gb/

(personal settings = Windows Color Scheme: Breeze Dark,  Editor Color Scheme: Breeze Dark)


***

Visual Studio Code - https://code.visualstudio.com/

(personal settings = (all plugins installed for file types), Monokai style (Color theme)
