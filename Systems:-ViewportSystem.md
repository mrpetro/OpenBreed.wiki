## Associated components
* **ViewportComponent**
* **PositionComponent**
* **CameraComponent**

## Purpose
This system is rendering each viewport entity with their associated camera entity FOV.

Viewport entities are using *PositionComponent* in world coordinates and *ViewportComponent* width and height to display view rectanagle of particular camera entity.

Camera entity and Viewport entity doesn't need to occupy same world.