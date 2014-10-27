I am really glad we have hired you. Everything is going as expected.

To the point.

Press SPACE to fire. Well  - we added a placeholder asset instead of bullets while we waited for the real assets to be ready but we forgot to swap the bullet assets.
Could you please replace them with a proper graphics? Maybe this will help you:

:email: 

> `core/.../entities/Bullet.java` is the file. The spritesheet with bullet graphics can be found in `android/assets/spritesheet.png`. [SpriteCutie](http://spritecutie.com) can make it less tedious to find specific sprite coordinates for the bullet graphics.

> This game will have to support two players at a later stage - you can get a bullet team accessing `this.team` (0 blue, 1 red). I already have similar thing in `core/.../entities/Player.java`.

> Anyway I am using [slightly enchanted](https://github.com/libgdx/libgdx/wiki/Managing-your-assets) AssetManager (`core/.../AsteroidAssetManager.java`) so you should probably try to follow the established patterns of the other assets.

Regards

\-\-

Joshua Hal

Producer