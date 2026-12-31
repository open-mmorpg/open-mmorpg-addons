# 2D Demo

<img src="https://github.com/open-mmorpg/open-mmorpg-addons/blob/master/Demo2D/dist/screenshot.png" alt="2D Demo" height="350">

A small top-down 2D world to try the kit's 2D support in: one map, a knight, a villager with a quest, wolves to fight and loot to pick up. Play it with the Top Down Controller or the Aim At Cursor Controller, and use it as an example for your own 2D game.

## Requirements

Version 1.0.0 needs OpenMMORPG v1.8.3 or later with its `Demo` folder, which has the menus, items and sounds the 2D demo uses.

It also needs at least one of these add-ons, version 1.0.0 or later:

- **Top Down Controller**: click to walk and attack.
- **Aim At Cursor Controller**: WASD to walk, and the knight faces the cursor.

## Usage

1. Install the add-on and one of the controllers with the Addon Manager.
2. Choose `Tools > Open MMORPG > 2D Demo > Set Up`. It adds the demo's scenes to your scene list and opens the init scene.
3. Press Play and create a character.
4. Talk to Runa by the wagon. With the Top Down Controller, click her. With the Aim At Cursor Controller, stand next to her and press `E`. She asks you to defeat three wolves, which live to the east and west.

To switch controllers, choose `Play with the Top Down Controller` or `Play with the Aim At Cursor Controller` in the same menu.

The 2D demo has its own database and scenes. It doesn't change the kit's demo or your own game, and its characters don't show up in either.

## Make your own 2D game from it

Copy what you change to a folder of your own, because an update replaces the add-on's folder.

| To change | Look at |
|---|---|
| A character's sprites | `Prefabs/Knight2D` > `CharacterModel2D`. Each action has a clip per direction from `Animations`. |
| An animation | The `AnimationClip2D` assets in `Animations`. Left uses the right-facing sprites with `Flip X` on. |
| The map | `Scenes/Meadow2D`, a normal Unity tilemap. The map's data is `GameData/Meadow2D`. |
| Monsters and items on the map | The spawn areas under `Spawns` in the map scene |
| The villager | `Prefabs/Villager2D`. `GameData/NpcDatabase2D` sets where she stands, her name and her first dialog. |
| The quest and what she says | `GameData/WolfHunt2D` and the dialogs in `GameData/Dialogs`, which start at `RunaGreeting` |
| How a dropped item looks | `Prefabs/LootPouch2D` |
| Which characters, monsters and maps the game has | `GameData/GameDatabase2D` |
| The switch to 2D | `GameInstance` in `Scenes/00Init-2D`: `Dimension Type`, `Game Database`, `Npc Database` and `Item Drop Entity Prefab` |

`Demo2DSortByY` draws what stands lower on the screen in front. Add it to your own characters and props.

## Remove it

Choose `Tools > Open MMORPG > 2D Demo > Remove Scenes from the Scene List`, then delete the add-on's folder.

## If something doesn't work

- **"Scene couldn't be loaded" when you press Play**: another build profile is active. Choose `Set Up` again.
- **The character doesn't move**: the demo has no controller. Install one of the two controllers, then choose `Set Up` again.
- **Set Up says tags and layers are missing**: choose `Tools > Open MMORPG > Install > Import Project Settings`, then restart Unity.

## Credits

The sprites are renders of the kit's own 3D models, taken from a fixed 45 degree camera:

- Trees, rocks, plants, the wagon, crates and other props, and the knight, the sword and the villager: [Quaternius](https://quaternius.com), CC0
- The wolf: Open MMORPG, generated with [Tripo](https://www.tripo3d.ai) on a paid plan, on a CC0 Quaternius rig
- The ground: Open MMORPG's grass and earth textures, with grass blades and pebbles drawn on top

The kit's `Demo/CREDITS.md` lists where each model comes from. The sounds are the kit's own and aren't part of the add-on.
