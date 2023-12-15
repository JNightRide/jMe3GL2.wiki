# Sprite

Para crear tu primer modelo 2.5D basta con generar los siguientes objetos:

```java
Sprite sprite = new Sprite(1, 1);

Geometry geom = new Geometry("Geom", sprite);
geom.setMaterial(MaterialUtilities.getUnshadedMaterialFromClassPath(assetManager, "Textures/blue_body_square_01.png"));
geom.setQueueBucket(RenderQueue.Bucket.Transparent);
```

Para dar transparencia a una geometría, es necesario establecer esta propiedad como: 
`setQueueBucket(RenderQueue.Bucket.Transparent);`, con esto ya tendrías tu primer modelo en escena.

>  **NOTA**
>
> jMe3GL2 utiliza una escala de 0 - 100% para generar los sprite, si tienes una textura que mide 10x20px, para no deformarlo utilizaremos los siguientes escalas los siguientes escalas: (1.0, 2.0) ó (2.0, 1.0) ya que el ancho es el doble que el largo.

## PROPIEDADES [ Malla Sprite ]

El objeto **jme3gl2.scene.shape.Sprite** cuenta con 2 constructores, la primera en donde solo requiere 2 parámetros, que son las dimensiones de tu sprite a crear:
`Sprite(float width, float height)`

La segunda requiere 6 parámetros `Sprite(float width, float height, int columns, int rows, int colPosition, int rowPosition)`, las dos primeras son las dimensiones,
los siguientes son:

3. Cantidad de imágenes que hay en la vertical (filas)
4. Cantidad de imágenes que hay en la horizontal (columnas)
5. Cual de todas desea utiliza en la horizontal
6. Cual de todas desea utiliza en la vertical.

**Métodos**

| Nombre - Método | Retorno | Descripción |
|----------|----------|----------|
| `flipH(bool)`    | void   | Puede voltear la textura de tu modelo horizontalmente   |
| `flipV(bool)`    | void   | Puede voltear la textura de tu modelo verticalmente  |
| `showIndex(int c, int r)`    | void   | Si la textura cuenta con más de una imagen en ella, selecciona una nueva según la posición dada.|


***

> [Siguiente](https://github.com/JNightRide/jMe3GL2/wiki/terreno%E2%80%90es)