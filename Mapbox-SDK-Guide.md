# Mapbox SDK Guide

We are using [*Mapbox SDK for Unity*](https://www.mapbox.com/unity-sdk/) to dynamically download data and create map tiles (and in the future our own layers) at run-time. In this section, I will explain how the classes in Mapbox SDK are structured and the roles of some of the important classes. Their Github repository can be found [here](https://github.com/mapbox/mapbox-unity-sdk).

**Disclaimer**: as it stands (July 2017), there is not much documentation available for Mapbox SDK for Unity as this was only released several months ago. I therefore can only cover the parts limited to what I have used for this application. Please disregard this documentation should there be a better, more relevant ones online.

## Architecture of Mapbox SDK

Refer to the following diagram that illustrates how the classes in Mapbox SDK relate to each other.

![mapbox architecture](arc image)

### Abstract Map
- Despite its name, this class is not abstract. This class is responsible for bridging the interaction between the `TileProvider` and `MapVisualizer`, and stores map information such as center coordinates and zoom levels. 
- I have created my own `CustomMap` class that is singleton and has more features than the `AbstractMap` class that comes with SDK.

### Map Visualizer
- This class keeps the reference all the three factories, namely Mesh, Terrain and Image. Its role is simply to communicate with all the factories when tiles are added/removed. The bulk of work is done in each factory.

### Tile Provider
- However its implementation (e.g. slippy, camera-bound etc.) in child classes, this is the class that dictates when to add or remove tiles. Here you can customize when the tiles should be loaded, for example, when the user pans the map or looks at an empty field where the tile is yet to be loaded. As mentioned before, the actual creation and removal of map tiles and their objects are implemented in each factory.
- I have implemented `CustomRangeTileProvider` that allows the user to pan, zoom and jump to a particular location on the map.

### Factories
The factories are responsible for downloading the vector/raster data and creating map game objects. There are three types of factories as you have seen in the diagram.

#### 1. Terrain factory
- There are two types of terrain factories: `FlatTerrainFactory` and `TerrainFactory`.
- `FlatTerrainFactory` simply creates a `quad` primitive for each tile added and puts the corresponding map image as texture on the quad to render a flat terrain, while `TerrainFactory` can be used to create 3D terrain with height information. We should stick to `FlatTerrainFactory` as we do not require much detail on the ground and need to find the trade-off between the quality/detail of the mesh and the performance of the application. 

#### 2. Image Factory
- This class is responsible for downloading the raster data which will be used as texture on the map terrain.

#### 3. Mesh Factory
- Without a doubt this is the most complicated out of the three. This class is responsible for creating and styling objects on the map, such as buildings, roads, vector layers, point of interests and so on.
- We are able to customize the layers in our Mapbox account. We should look into how to achieve this and overlay our own data on the map in the future.

## How map objects are created
As mentioned before, Mesh Factory creates the game objects on the map. Here I will explain the basic flow of how this is done.

### Layer Visualizers
- As you can see from the above diagram, there is a `0..*` multiplicity relationship between Mesh Factory and Layer Visualizers. Each Layer Visualizer, if used at all, will be used to create a particular type of map objects (this is referred to as **key**: for example, in the `MeshGenerationBasics` example, there is one `VectorLayerVisualizer` for buildings and another for roads. 
- Each Layer Visualizer is assigned `ModifierStack` that contains `Modifier` classes, each of which dictates how a particular feature of that layer should be styled. Default Modifier Stack exists as a fallback for when the style of a feature is not assigned in the main stack. The following diagram shows what kind of modifiers are available.

![modifiers](layers)

- As the diagram illustrates, there are two types of modifiers: `GameObjectModifier` and `MeshModifier`. We have not explored the use of Mesh Factory, so this is for you to do.

## Learning resources

1. `Asset -> Mapbox -> Examples` folder contains a variety of use cases for all the classes mentioned above. You can find the explanation for each of the examples [here](https://www.mapbox.com/mapbox-unity-sdk/docs/03-examples.html).

2. The documented APIs can be found [here](https://www.mapbox.com/mapbox-unity-sdk/api/).







