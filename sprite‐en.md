# Sprite

To create your first 2.5D model, simply generate the following objects:

```java
Sprite sprite = new Sprite(1, 1);

Geometry geom = new Geometry("Geom", sprite);
geom.setMaterial(MaterialUtilities.getUnshadedMaterialFromClassPath(assetManager, "Textures/blue_body_square_01.png"));
geom.setQueueBucket(RenderQueue.Bucket.Transparent);
```

To make a geometry transparent, you must set this property to: 
`setQueueBucket(RenderQueue.Bucket.Transparent);`, With this you will have your first model on stage..

>  **NOTE**
>
> jMe3GL2 uses a scale of 0 - 100% to generate the sprites, if you have a texture that measures 10x20px, in order not to deform it we will use the following scales: (1.0, 2.0) or (2.0, 1.0), since the width is twice the high.

## PROPERTIES [ Sprite Mesh ]

The **jme3gl2.scene.shape.Sprite** object has 2 constructors, the first where it only requires 2 parameters, which are the dimensions of your sprite to create.:
`Sprite(float width, float height)`

Constructor No. 2 requires 6 parameters `Sprite(float width, float height, int columns, int rows, int colPosition, int rowPosition)`, the first two are the dimensions,
the following are:

3. Number of vertical images (rows)
4. Number of horizontal images (columns)
5. Horizontal position
6. Vertical position

**Methods**

| Name - Method | Return | Description |
|----------|----------|----------|
| `flipH(bool)`    | void   | You can flip your model texture horizontally. |
| `flipV(bool)`    | void   | You can flip your model's texture vertically. |
| `showIndex(int c, int r)`    | void   | If the texture has more than one image, select a new one based on the given position. |


***

> [Next](https://github.com/JNightRide/jMe3GL2/wiki/terreno%E2%80%90en)