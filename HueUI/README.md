# HueUI

**HueUI** is a UI theming and rapid prototyping addon for [**Open MMORPG**](https://github.com/open-mmorpg/OpenMMORPG). It allows you to completely restyle your game user interface using theme files, dramatically speeding up UI iteration and enabling easy modification of your theme in the future.

<img src="https://github.com/open-mmorpg/open-mmorpg-addons/blob/master/HueUI/dist/screenshot.png" alt="HueUI" height="350">


## Requirements

Version 1.1.0 needs OpenMMORPG v1.6.9 or later.

## Known issues

- The prefabs in `Prefabs/NightBlade` were built on NightBlade's UI and data, and open in Open MMORPG with missing prefabs and references.
- The text components use TextMesh Pro's LiberationSans font: import TMP Essential Resources.

## Features

- **Theme Manager**  
  - Apply an entire HueUITheme to your project with one click

- **14 Core UI Components** (primitives for fast composition)
  - Basic: Text, Title, Button, Divider, Input Field, Toggle, Scrollbar
  - Layout: Container, Panel, Panel Group, Grid Container, List Container  
  - Game-specific: Item Title, Selected Item

- **Customizable Component Editors**  
  - Edit component settings (Primary/Default button style or Left/Center/Right Panel position for example)  
  - Per-component overrides
  - Visual preview in editor

- **Extensive Theme Properties** (80+)  
  Colors, fonts, paddings, borders... perfect for deep customization or commercial theme packs

- **Built-in Prototyping Assets**  
  - Fantasy-style backgrounds and decorative dividers
  - Ready-to-use texture atlases

- **Prefabs**  
  Pre-configured combinations of HueUI + Open MMORPG components  
  (currently focused on **Home scene** – more coming)


## Why HueUI?

| Goal                          | Without HueUI                          | With HueUI                                   |
|-------------------------------|----------------------------------------|----------------------------------------------|
| Change game art style         | Manual sprite replacement everywhere   | Swap 1 theme file                            |
| Sell custom UI themes         | Very hard / per-component work         | Theme file = complete style package          |
| Prototype new interface       | Slow, lots of duplicated work          | Fast composition with primitives + prefabs   |
| Consistent look across menus  | Easy to miss elements                  | Everything inherits from central theme       |


## Roadmap

- [ ] More Open MMORPG built-in UI elements HueUI-compatible (CanvasGameplay)
- [ ] Additional UI components
- [ ] Component animations


## Credits

- **Fantasy UI Borders** by Kenney — [https://www.kenney.nl/assets/fantasy-ui-borders](https://www.kenney.nl/assets/fantasy-ui-borders) (CC0)
- All other placeholder sprites/textures are either custom-made or derived from CC0 sources


## Contributing

Pull requests welcome! Especially:

- New UI components
- Example themes
- Bug fixes for specific Open MMORPG scenes

Created with ❤️ for the NightBlade community by Denarii Games.
