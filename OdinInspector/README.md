# Odin Inspector

<img src="https://github.com/open-mmorpg/open-mmorpg-addons/blob/master/OdinInspector/dist/screenshot.gif" alt="OdinInspector" height="350">

Odin Inspector provides more efficient and enjoyable gamedata editing.

Odin Inspector is a [paid addon](https://assetstore.unity.com/packages/tools/utilities/odin-inspector-and-serializer-89041).

## Requirements

Version 1.1.0 needs OpenMMORPG v1.6.9 or later. Earlier versions of this add-on don't compile on v1.6.9.

## Known issues

- `OdinGameplayRule` is a copy of an older kit's `DefaultGameplayRule`. It compiles on v1.6.9 but lacks later kit rules: damage reduced by resistance, weight counted across all weapon sets, status effects applied to yourself when attacking or being hit, and the fall-damage death changes. Use the kit's `DefaultGameplayRule` unless you need this one.
