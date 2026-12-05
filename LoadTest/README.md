# Load Test Base Scene

<img src="https://github.com/open-mmorpg/open-mmorpg-addons/blob/master/LoadTest/dist/screenshot.png" alt="LoadTest" height="350">

Load Test base scene and Build Profile.

- Base scene has 25 spawners that spawn 500 monsters and 500 harvestable entities on a 500x500 terrain.
- Build Profile LoadTest-Windows automatically builds with just the LoadTest scene.

## Requirements

Version 1.1.0 needs OpenMMORPG v1.6.9 or later. Earlier versions of this add-on don't compile on v1.6.9.

## Known issues

- The scenes and `LoadTest-GameDatabase` were built on NightBlade's demo data and reference prefabs and game data Open MMORPG doesn't ship. Rebuild the database and the spawners from the kit's demo data before use.
