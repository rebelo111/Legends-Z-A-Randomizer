# Pokémon Legends: Z-A Randomizer

Randomizes wild Pokémon and trainer teams in **Pokémon Legends: Z-A**, including the **Mega Dimension DLC**.

**Easy to install: unzip it, drag one folder onto your SD card, and play.**

No Trinity Mod Loader, no flatc, no .bat converters, no rebuilding anything. You don't need the dumpster fire that is Trinity Mod Loader or the old Z-A randomizer mod, just one folder.

## Requirements

- A Switch running **Atmosphère**
- **Pokémon Legends: Z-A version 2.0.2** (it won't work on other versions)

## How to install

1. Download **[ZA-Randomizer-v2.0.2.zip](ZA-Randomizer-v2.0.2.zip)** and unzip it.
2. Put your Switch's SD card in your PC (or connect it with hekate's USB tools).
3. Drag the **`atmosphere`** folder onto the **root** of the SD card. If Windows asks, merge folders and replace files.
4. Start the game. Done!

Hold **L** while starting the game to play without mods.

## What's randomized

- **Wild Pokémon everywhere:** Wild Zones, outside the zones, dungeon areas and Hyperspace (DLC). Alphas included.
- **Chaos mode:** every spawn slot gets its own random Pokémon, so each zone has lots of variety (359 different species can show up in the wild).
- **Trainer teams.** Trainers who Mega Evolve keep their Mega Pokémon.
- **Legendary and mythical Pokémon** can show up in the wild and on trainer teams.

## What's not changed

- **Starters:** you still choose Chikorita, Tepig or Totodile.
- **Story, side quests and boss fights:** story battles, side quests (like the Sableye quest), Rogue Mega bosses and event encounters stay as normal, so the game can't get stuck.

## How to uninstall

On your SD card, open `atmosphere/contents/0100F43008C44000/romfs` and delete:

- `arc/data.trpfd`
- `world/ik_data/field/pokemon/encount_data/encount_data/encount_data_array.bin`
- `world/ik_data/trainer/trdata/trdata_array.bin`

## Good to know

- **Back up your save** first (JKSV or Checkpoint).
- **Mod conflicts:** other Z-A mods that include their own `arc/data.trpfd` will conflict with this one.
- **Crash on startup?** If you have an `exefs` folder in `atmosphere/contents/0100F43008C44000`, it may be from another game version. Rename it to `exefs_off` and try again.
- **Don't play online** or in ranked battles with mods installed.
