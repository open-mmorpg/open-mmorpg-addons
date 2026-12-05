# Tutorial

<img src="https://raw.githubusercontent.com/open-mmorpg/open-mmorpg-addons/refs/heads/master/Tutorial/dist/screenshot.png" width=600 />

Adds Tutorial GameData that can be displayed when entering a trigger or a UIBase window is shown, for example, instructions on how to allocate Skill points.

- add an ID to the Tutorial GameData and it will only be shown once, saving visibility as PlayerPref

## Requirements

Version 1.1.0 needs OpenMMORPG v1.6.9 or later. Earlier versions of this add-on don't compile on v1.6.9.

## Known issues

- The `TutorialTrigger` prefab names a tutorial asset from the project it was made in; assign one of yours.
- `UITutorial` uses TextMesh Pro's LiberationSans font: import TMP Essential Resources.

## Usage

1. add UITutorial to UICanvasGameplay and reference in UISceneGameplay component
2. place a TutorialTrigger prefab in scene and reference a Tutorial data object
