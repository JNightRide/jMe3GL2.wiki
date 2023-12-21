# Clase - TileMap

## TileMap - Simple

Los **TileMap** en **jMe3GL2** son un conjunto de geometrías (sprite) procesadas por un ‘renderizador’ que aplica las propiedades correspondientes a cada una de sus hojas.

Una manera fácil de utilizar este objeto es a través de la clase utilidades `TileMapUtilities`, solo hay que tener en cuenta la cantidad de sprites integrados en la textura que se desea utilizar:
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
        
/* Agregar el nodo mapa en la escena */
rootNode.attachChild(myMap);
```

En este caso hay 22 x 12, se utiliza lo siguiente `getTileMap(String id, String path, int cs, int rs, AssetManager assetManager)` para generar un nodo mapa; `getTile(int cp, int rp, float w, float h, float x, float y, float z, boolean coll)` para generar un **Tile** con las propiedades predeterminadas donde se especifica la posición que tomará este sprite, el tamaño así como su cuerpo físico.

## TileMap - Avanzado

Es posible que el método anterior quede corto, para ello es necesario crear una renderizador personalizado para tus TileMap, implementando:

* **Tilesheet**: Administrador de los gestores del `TileMap`. 
* **SpritesheetPhysics**: Gestiona  los cuerpos físicos de los `Tile` que se agregan al nodo `TileMap`.
* **Spritesheet**: El encargado de crear la geometría (modelos 2.5D) del `TileMap`.

### Ejemplo:

Administrador de física y cuerpos JME personalizado:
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

Para el renderizado de los modelos, se utiliza la interfaz `Spritesheet`, donde cada objeto **Tile** y **TileMap** proporcionan sus propiedades únicas.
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
        /* Acutlización de la geometría. */
    }
}
```

Ya implementadas los 2 renderizadores, tanto de los modelos como los cuerpos físicos del mundo.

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

Ahora podemos proceder a crear nuestro `TileMap` personalizado con las propiedades que personalicemos.

> NOTA: 
>
> `tileMapPer.setPhysicsSpace(dyn4jAppState.getPhysicsSpace())` y `tileMapPer.setTilesHeet(MyTilesheet.getMyTilesheet())` tiene que establecerse antes de empezar a agregar los hijos **Tile** al nodo **TileMap** deseado. 
```java
//--------------------------------------------------------------------------------------------------------------
//                                  MAPA PERSONALIZADA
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

Cada `Tile` obligatoriamente cuenta con un objeto `Properties` donde se aloja las características de cada sprite. Este objeto puede almacenar todo los tipos de datos primitivos, Savable, Buffer y números de gran tamaño. 

Requiere un poco más de trabajo, pero el resultado puede asombrarte. Todo depende de tu imaginación…

> NOTA: La propiedad **Id** es un identificador único, esto se puede omitir anulando el método `addTile(final Tile tile)`. 