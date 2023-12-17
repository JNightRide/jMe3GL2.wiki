# Animaciones 

**jMe3GL2** proporciona 3 clases-control para gestionar animaciones:
* IndexAnimatedSprite
* AnimatedSprite
* RibbonBoxAnimationSprite

> NOTA: Siempre las animaciones van agregadas como control de las geometrías, y limita su velocidad para que las animaciones se apliquen por igual en cualquier equipo.

## IndexAnimatedSprite

Si se tiene un conjunto de sprite en una textura y dentro de ello está una animación, esta clase es perfecta en esta situación dado que recorre esa textura. 

### Ejemplo:

```java
Geometry animIndexGeom = new Geometry("AnimIndex", new Sprite(1, 1, 20, 20, 0, 12));
animIndexGeom.setMaterial(MaterialUtilities.getUnshadedMaterialFromClassPath(assetManager, "Textures/monochrome_tilemap_transparent_packed.png"));
animIndecGeom.setQueueBucket(RenderQueue.Bucket.Transparent);

IndexAnimatedSprite indexAnimatedSprite = new IndexAnimatedSprite();
indexAnimatedSprite.addAnimation("idle", new Integer[] {
    240, 241, 242, 243, 244, 245, 246
});

animIndexGeom.addControl(indexAnimatedSprite);

indexAnimatedSprite.setSpeed(0.60F);
indexAnimatedSprite.playAnimation("idle", 0.1F);

rootNode.attachChild(animIndexGeom);
```

## AnimatedSprite

Es similar a `IndexAnimatedSprite` con la diferencias que las texturas son independientes.