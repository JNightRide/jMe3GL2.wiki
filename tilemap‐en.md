# Class - TileMap

## TileMap - Simple

The **TileMap** in **jMe3GL2** are a set of geometries (sprite) processed by a 'renderer' that applies the corresponding properties to each of its sheets.

An easy way to use this object is through the `TileMapUtilities` utility class, you just have to take into account the number of sprites integrated into the texture you want to use:
```java
TileMap myMap = TileMapUtilities.getTileMap("myId-001", "Textures/tilesheet_complete.png", 22, 12, assetManager);
myMap.setPhysicsSpace(dyn4jAppState.getPhysicsSpace());

//--------------------------------------------------------------------------------------------------------------\\
myMap.addTile(TileMapUtilities.getTile(1, 3, 1, 1, 2, -3, 0, true));
myMap.addTile(TileMapUtilities.getTile(2, 3, 1, 1, 3, -3, 0, true));
myMap.addTile(TileMapUtilities.getTile(5, 4, 1, 1, 4, -3, 0));

//--------------------------------------------------------------------------------------------------------------\\
myMap.addTile(TileMapUtilities.getTile(1, 3, 1, 1, 4, -2, 0, true));
myMap.addTile(TileMapUtilities.getTile(3, 3, 1, 1, 5, -2, 0, true));
myMap.addTile(TileMapUtilities.getTile(0, 5, 1, 1, 5, -3, 0, true));
        
/* Add the map node to the scene */
rootNode.attachChild(myMap);
```

In this case there are 22x12, the following `getTileMap(String id, String path, int cs, int rs, AssetManager AssetManager)` is used to generate a map node; `getTile(int cp, int rp, float w, float h, float x, float y, float z, boolean coll)` to generate a **Tile** with the default properties where the position that this sprite will take is specified, the size as well as his physical body.

## TileMap - Advanced

It is possible that the previous method falls short, for this it is necessary to create a custom renderer for your `TileMap`, implementing:

* **Tilesheet**: Administrator of `TileMap` managers.
* **SpritesheetPhysics**: Manages physical `Tile` bodies that are added to the `TileMap` node.
* **Spritesheet**: Manage the geometry (2.5D models) of the `TileMap`.

### Example:

Custom JME physics and bodies manager:
```java
public class MySpritesheetPhysics implements SpritesheetPhysics {
    private PhysicsSpace<PhysicsBody2D> physicsSpace;
    
    @Override
    public void onAttachTile(Geometry geom) {
        if (isPhysicsSpace()) {
            PhysicsBody2D body2D = geom.getControl(PhysicsBody2D.class);
            if (body2D != null) {
                physicsSpace.addBody(body2D);
            }
        }
    }
    
    @Override
    public void onDetachTile(Geometry geom) {
        if (isPhysicsSpace()) {
            PhysicsBody2D body2D = geom.getControl(PhysicsBody2D.class);
            if (body2D != null) {
                physicsSpace.removeBody(body2D);
            }
        }
    }
    
    @Override
    public void setPhysicsSpace(PhysicsSpace<PhysicsBody2D> physicsSpace) {
        this.physicsSpace = physicsSpace;
    }

    private boolean isPhysicsSpace() {
        return physicsSpace != null;
    }

    @Override public void onTileUnassociated(Geometry geometry) { }
    @Override public void onTransformChange(Geometry geometry) { }
    @Override public void onMaterialChange(Geometry geometry) { }
    @Override public void onMeshChange(Geometry geometry) { }
}
```

To render the models, the `Spritesheet` interface is used, where each **Tile** and **TileMap** object provides its unique properties.
```java
public class MySpritesheet implements Spritesheet {
    @Override
    public Geometry render(TileMap tileMap, Tile tile, AssetManager assetManager) {
        Properties properties = tile.getProperties();
        Properties proMap = tileMap.getProperties();

        Sprite sprite = new Sprite(properties.optFloat("w"), properties.optFloat("h"), proMap.optInt("cls"),
                                    proMap.optInt("rs"), properties.optInt("c"), properties.optInt("r"));

        Geometry geom = new Geometry(properties.optString("name"), sprite);
        Material mat;
        if (properties.optBoolean("unshaded", true)) {
            mat = MaterialUtilities.getUnshadedMaterialFromClassPath(assetManager, properties.optString("text"));
            mat.setColor("Color", properties.optSavable("color", ColorRGBA.White));
        } else {
            mat = MaterialUtilities.getLightingMaterialFromClassPath(assetManager, properties.optString("text"));
        }

        geom.setMaterial(mat);
        geom.setQueueBucket(properties.optEnum("bucket", RenderQueue.Bucket.Transparent));
        return geom;
    }

    @Override
    public void update(TileMap tileMap, Tile tile, AssetManager assetManager, Geometry geometry) {
        /* Geometry update. */
    }
}
```

The 2 renderers have already been implemented, both for the models and for the physical bodies of the world.

```java
public class MyTilesheet implements Tilesheet {
    private static final MyTilesheet MY_TILESHEET;
    static {
        MY_TILESHEET = new MyTilesheet();
    }

    public static MyTilesheet getMyTilesheet() {
        return MY_TILESHEET;
    }

    private final MySpritesheet mySpritesheet = new MySpritesheet();
    private final MySpritesheetPhysics mySpritesheetPhysics = new MySpritesheetPhysics();

    private MyTilesheet() {}

    @Override
    public Spritesheet getSpritesheet() {
        return this.mySpritesheet;
    }

    @Override
    public SpritesheetPhysics getSpritesheetPhysics() {
        return this.mySpritesheetPhysics;
    }
}
```

Now we can proceed to create our custom `TileMap` with the properties that we customize.

> NOTE: 
>
> `tileMapPer.setPhysicsSpace(dyn4jAppState.getPhysicsSpace())` and `tileMapPer.setTilesHeet(MyTilesheet.getMyTilesheet())` must be set before starting to add **Tile** children to the desired **TileMap** node.
```java
//--------------------------------------------------------------------------------------------------------------
//                                  CUSTOM MAP
//--------------------------------------------------------------------------------------------------------------
TileMap tileMapPer = new TileMap(assetManager, "MyTileMap");
tileMapPer.setPhysicsSpace(dyn4jAppState.getPhysicsSpace());
tileMapPer.setTilesHeet(MyTilesheet.getMyTilesheet());

Properties mapProperties = new Properties();
mapProperties.put("cls", 20);
mapProperties.put("rs", 20);

tileMapPer.setProperties(mapProperties);
rootNode.attachChild(tileMapPer);

// -------------------------------------------------------------------------------------------------------------
Tile tile = new Tile();
Properties tilPro = new Properties();
tilPro.put("Id", "0001");
tilPro.put("w", 1);
tilPro.put("h", 1);
tilPro.put("c", 7);
tilPro.put("r", 4);
tilPro.put("color", ColorRGBA.randomColor());
tilPro.put("text", "Textures/monochrome_tilemap_transparent_packed.png");

tile.setProperties(tilPro.clone());
tileMapPer.addTile(tile);

tile = new Tile();
tilPro.put("Id", "0002");
tilPro.put("c", 8);
tilPro.put("r", 4);
tilPro.put("loc", new Vector3f(1, 0, 1));
tilPro.put("color", ColorRGBA.randomColor());

tile.setProperties(tilPro.clone());
tileMapPer.addTile(tile);

tile = new Tile();
tilPro.put("Id", "0003");
tilPro.put("c", 9);
tilPro.put("r", 4);
tilPro.put("loc", new Vector3f(2, 0, 1));
tilPro.put("color", ColorRGBA.randomColor());

tile.setProperties(tilPro.clone());
tileMapPer.addTile(tile);
```

Each `Tile` necessarily has a `Properties` object where the characteristics of each sprite are housed. This object can store all primitive, saveable, buffer, and big-number data types.

It requires a little more work, but the result may surprise you. It all depends on your imagination...

> NOTE: The **Id** property is a unique identifier; this can be bypassed by overriding the `addTile(final Tile Tile)` method. 