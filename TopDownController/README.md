# Top Down Controller

<img src="https://github.com/open-mmorpg/open-mmorpg-addons/blob/master/TopDownController/dist/screenshot.png" alt="Top Down Controller" height="350">

Click-to-move controls in the style of action RPGs: a fixed camera above the character, hold the left mouse button to keep walking, hold it on an enemy to keep attacking. For 3D and 2D games.

## Requirements

Version 1.0.0 needs OpenMMORPG v1.8.3 or later.

## Usage

1. Install the add-on with the Addon Manager.
2. Open `Tools > Open MMORPG > Top Down Controller > Setup` and click **Use Top Down Controller**.
3. Open your init scene and press Play.

**Go back** in the same window gives your game the controller it had before. The window picks the 3D or the 2D version from your `GameInstance`'s dimension type.

By hand, it's the same as assigning `Prefabs/TopDownPlayerCharacterController` (or `TopDownPlayerCharacterController2D`) to `GameInstance` > `Default Controller Prefab`.

## Controls

| Input | What it does |
|---|---|
| Click on the ground | Walk there |
| Hold on the ground | Keep walking towards the cursor |
| Click on an enemy | Walk to it and attack once |
| Hold on an enemy | Keep attacking until you let go |
| Click on an NPC, a dropped item, a building | Walk to it and use it, or pick it up |
| Right-click on something that can be held | Its second action |
| Hotkeys | The kit's own |

Sheathed weapons are drawn on the way to an enemy, or before a skill.

## Change the camera

The camera is fixed: it looks down at 40° from 12 m away. To change it:

1. In the setup window, click **Make my own copy**. It copies the controller and its camera to `Assets/MyControllers`, where an update of the add-on doesn't replace them, and uses the copy.
2. Open the copied camera prefab and change the zoom distance (start, min and max), the X rotation (start, min and max) or the field of view. In 2D, change the camera's orthographic size.

## 2D games

Set the dimension type of your `GameInstance` to 2D, then use the setup window as above. The kit's demo is 3D only, so you need your own 2D maps and sprite characters (`CharacterModel2D` or `AnimatorCharacterModel2D`). The ground doesn't need colliders.

## If something doesn't work

- **The game still uses the old controller**: a scene can override the prefab. Open your init scene, then open the setup window: it lists the `GameInstance` in that scene too.
- **An error about a missing camera when you enter the world**: the controller uses the minimap camera, underwater effect and target marker from the kit's `Demo` folder. If you deleted that folder, make your own copy of the prefabs and assign yours.
- **Clicks don't reach the ground**: the ground needs a collider (3D only) and no full-screen UI in front of it.

## Credits

Ported from [TopDownController](https://github.com/suriyun-mmorpg/UnityMultiplayerARPG_TopDownController) by Ittipon Teerapruettikulchai (insthync), MIT License.
