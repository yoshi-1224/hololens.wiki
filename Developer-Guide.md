# Developer Guide

This section will explain how specific features of the application are handled behind the scene by mentioning the relevant classes and how they work together to achieve that feature.


## Map layer and camera culling

- We have created two custom mask layers, namely `VisibleTiles` and `InvisibleTiles` to selectively show the loaded map tiles. In short, the camera in Unity has a field called `Culling Mask` which allows us to choose which layers the camera should render. When `gameobject.layer` is set to `VisibleTiles` it will be visible to the camera, and the opposite applies for `InvisibleTiles`

- the reason why we are doing layer masks is that it allows us cache the loaded map tiles. Consider the case without this; then every time the user pans the map we will have to instantiate and destroy the corner tiles. This is clearly not efficient. By simply selecting an area to be rendered visible to the user, even when the user pans away from the tiles we can keep the tiles in the scene.

## Managers that keep track of objects on map

- Currently, there are three types of objects that can be placed on the map: buildings, pins and polygons. The instantiation and management of each of these types of objects are handled by a dedicated manager. These are:

- `PolygonManager.cs` for polygons
- `BuildingManager.cs` for buildings
- `PinnedLocationManager.cs` for pins

As shown in the diagram, these three classes all inherit from `CoordinateBoundObjectsManagerBase`. This base class defines methods that handle the loading of coordinate bound objects (i.e. buildings, polygons, pins) when a map tile containing that coordinate is loaded. 


## Pan and zoom on the map

### Panning

- the pan buttons will call `CustomRangeTileProvider.cs` class's `PanTowards(direction)` method with the Direction enum as the argument. When the map pans, ALL of the map tiles will be shifted by 1-tile unit in that direction, which is specified by `float UnityTileSize` in `CustomMap.cs`. Then, the layer mask of each tiles will be adjusted so that only the ones at the center will show. 

### Zooming

- the zoom buttons will call `CustomRangeTileProvider.cs` class's `ChangeZoom(zoomDirection)` method with ZoomDirection enum as the argument. When this method is called, all the tile objects will be destroyed (this is just how Mapbox handles different zoom sizes). This means that every object which is a child of a tile will also be destroyed, such as buildings and the polygons the user has instantiated. To avoid this, the following snippet is run in each of the `Coordinate

`

- 



