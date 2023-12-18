# Background - Terrain

> ## Background

There are several ways to generate a '2D' background or terrain with jme3, this is just one of many ways to do it.

You can use an image as a background through a sprite as follows:

```java
Sprite spriteBG = new Sprite(20, 10);
spriteBG.scaleTextureCoordinates(new Vector2f(2, 1));

Geometry bg = new Geometry("Background", spriteBG);
bg.setMaterial(MaterialUtilities.getUnshadedMaterialFromClassPath(assetManager, "Textures/backgroundForest.png"));
bg.move(0, 0, -1);
```

We have warped the texture (20x10), to compensate for a coordinate scale (2, 1). This is done to stretch the image twice horizontally.

> ## Terrain

To generate a terrain, we can do the following. Using the same technique to create backgrounds..
```java
Sprite floorSprite = new Sprite(20, 1);
floorSprite.scaleTextureCoordinates(new Vector2f(20, 1));

Geometry floor = new Geometry("Ground", floorSprite);
floor.setMaterial(MaterialUtilities.getUnshadedMaterialFromClassPath(assetManager, "Textures/ground.png"));
floor.setLocalTranslation(0, -4, 0);
```

***

Of course a simple static geometry (ground) only serves to decorate our world, to give it life we ​​will apply physics (Click on next).

> [Next](https://github.com/JNightRide/jMe3GL2/wiki/fisica%E2%80%90en)

