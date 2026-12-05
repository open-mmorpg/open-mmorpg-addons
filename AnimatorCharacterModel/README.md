# Animator Character Model

<img src="https://raw.githubusercontent.com/open-mmorpg/open-mmorpg-addons/refs/heads/master/AnimatorCharacterModel/dist/screenshot.png" width=600 />

Minimally tested implementation of Animator and Animation Character Models by [Ittipon Teerapruettikulchai](https://github.com/suriyun-mmorpg/UnityMultiplayerARPG_ObsoleteCharacterModels) (insthync).

## Requirements

Version 1.1.0 needs OpenMMORPG v1.6.9 or later. Earlier versions of this add-on don't compile on v1.6.9.

## Known issues

- The demo prefabs `BaseCharacterAnim-CE` and `BaseEnemyAnim-CE`, and the two animator controllers, still name animation clips from the old kit's demo that Open MMORPG doesn't ship (idle, move, hurt, dead and attack, which also fill the jump, fall and landed slots), and `BaseCharacterAnim-CE`'s animator controller is missing. Assign your own.
