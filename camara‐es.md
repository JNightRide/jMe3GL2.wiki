# Cámara

La cámara predeterminada que ofrece JME no está configurada para nuestras escenas en 2.5D. Para esto jMe3GL2 proporciona un objeto que soluciona este problema de manera fácil.

```java
Camera2DRenderer camera2DRenderer = new Camera2DRenderer(Camera2DRenderer.GLRendererType.GL_2D, 4.5F, 0.01F);
camera2DRenderer.getJme3GL2Camera().setProperty("InterpolationByTPF", false);
stateManager.attach(camera2DRenderer);
```