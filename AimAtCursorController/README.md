# Aim At Cursor Controller

<img src="https://github.com/open-mmorpg/open-mmorpg-addons/blob/master/AimAtCursorController/dist/screenshot.png" alt="Aim At Cursor Controller" height="350">

Twin-stick style controls: move with WASD, and the character always faces the cursor. A fixed camera above the character. For 3D and 2D games.

## Requirements

Version 1.0.0 needs OpenMMORPG v1.8.3 or later.

## Usage

1. Install the add-on with the Addon Manager.
2. Open `Tools > Open MMORPG > Aim At Cursor Controller > Setup` and click **Use Aim At Cursor Controller**.
3. Open your init scene and press Play.

**Go back** in the same window gives your game the controller it had before. The window picks the 3D or the 2D version from your `GameInstance`'s dimension type.

By hand, it's the same as assigning `Prefabs/AimAtCursorPlayerCharacterController` (or `AimAtCursorPlayerCharacterController2D`) to `GameInstance` > `Default Controller Prefab`.

## Controls

These are the kit's default keys. They follow your `GameInstance`'s input settings.

| Input | What it does |
|---|---|
| WASD | Move, relative to the camera |
| Mouse | Aim: the character faces the cursor |
| Left mouse button or T | Attack in that direction, hold to keep attacking |
| E | Talk to an NPC, open a door, use a warp portal |
| F | Pick up a nearby item |
| Q | Dash |
| Space | Jump |
| Left Shift | Sprint on or off |
| Hotkeys | The kit's own |

Sheathed weapons are drawn before an attack or a skill. On mobile, the second joystick aims.

## Change the camera

The camera is fixed: it looks down at 40° from 12 m away. To change it:

1. In the setup window, click **Make my own copy**. It copies the controller and its cameras to `Assets/MyControllers`, where an update of the add-on doesn't replace them, and uses the copy.
2. Open the copied camera prefab and change the zoom distance (start, min and max), the X rotation (start, min and max) or the field of view. In 2D, change the camera's orthographic size.

## 2D games

Set the dimension type of your `GameInstance` to 2D, then use the setup window as above. The kit's demo is 3D only, so you need your own 2D maps and sprite characters (`CharacterModel2D` or `AnimatorCharacterModel2D`).

## Known limits

- There are no controls for sitting or climbing ladders.

## If something doesn't work

- **The game still uses the old controller**: a scene can override the prefab. Open your init scene, then open the setup window: it lists the `GameInstance` in that scene too.
- **An error about a missing camera when you enter the world**: the controller uses the minimap camera, underwater effect and target marker from the kit's `Demo` folder. If you deleted that folder, make your own copy of the prefabs and assign yours.
- **The character doesn't attack**: it can't in a safe area, such as the demo's village.

## Credits

Ported from [AimAtCursorController](https://github.com/suriyun-mmorpg/UnityMultiplayerARPG_AimAtCursorController) by Ittipon Teerapruettikulchai (insthync), MIT License.
