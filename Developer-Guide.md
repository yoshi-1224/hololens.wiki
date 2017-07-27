# Developer Guide

This guide will explain how specific features of the application are implemented behind the scene by describing the relevant classes and how they work together to achieve a particular feature.

## Before reading this guide

### Get familiar with the following design patterns

1. Object pool pattern

- To avoid unnecessary memory allocation by calls such as `Instantiate` and `Destroy` while running the application to boost performance. 

2. Singleton

- To have a particular manager class directly accessible from any scripts, as well as preventing the instantiation of a second instance of that class.

3. Observer pattern

- To reduce coupling between scripts and to make scripts reusable and flexible to combine with other scripts.

4. Factory pattern

- This pattern can be observed in Mapbox SDK factories, namely **TerrainFactory**, **ImageFactory** and **MeshFactory**.

### Read the guide for HoloToolkit as well as Mapbox SDK for Unity

-----

## Map layer and camera culling

We have created two custom mask layers, namely `VisibleTiles` and `InvisibleTiles` to selectively display parts of the loaded map. In short, a camera in Unity has a field called `Culling Mask` which allows us to choose which layers the camera should render. When `gameobject.layer` is set to `VisibleTiles` it will be visible to the user, and the opposite applies for `InvisibleTiles`.

The reason why we are using layer masks is that it allows us cache the loaded map tiles. Consider the case without this; then every time the user pans the map we may have to instantiate and destroy the corner tiles. This is clearly not efficient. By simply selecting an area to be rendered visible to the user, even when the user pans away from the tiles we can keep the tiles in the scene.

## Keeping track of objects on map

### CoordinateBoundObject struct

This struct is used to store a gameObject on the map and its coordinates together so that the user can perform actions like zooming in/out on the map and jumping to the location of a specific gameObject.

diagram

### CoordinateBoundObject Managers

Currently, there are three types of objects that can be placed on the map: buildings, pins and polygons. The instantiation and management of each of these types of objects are handled by a dedicated manager as shown below:

diagram

As shown in the diagram, the three classes all inherit from `CoordinateBoundObjectsManagerBase`. This base class defines methods that handle the loading of coordinate-bound game objects (i.e. buildings, polygons, pins) when a map tile containing that coordinate is loaded. They also make sure that game objects they manage will not be deleted together with the map tiles on zoom change, as explained later in the zoom section.

## Pan and zoom on the map

### Panning

- The pan buttons will call `CustomRangeTileProvider.cs` class's `PanTowards(direction)` method with the `Direction` enum as the argument. When the map pans, ALL of the map tiles will be shifted by 1-tile unit in that direction, which is specified by `float UnityTileSize` in `CustomMap.cs`. Then, the layer mask of each tiles will be adjusted so that only the ones at the center will be set to `VisibleTiles` layer and therefore rendered visible to the camera.

- Regardless of whether new tiles should be loaded on panning, `LoadNewTiles` Coroutine will be called. This Coroutine will loop through map tile ids that should be visible to the user one by one each frame, and if not yet loaded, will load that tile. The same will apply when the user jumps to the coordinate of a building, polygon or pinned location.

### Zooming

- The zoom buttons will call `CustomRangeTileProvider.cs` class's `ChangeZoom(zoomDirection)` method with `ZoomDirection` enum as the argument. When this method is called, all the current tile objects will be destroyed (this is just how Mapbox handles different zoom sizes). This means that every object which is a child of a tile will also be destroyed, such as buildings and the polygons the user has instantiated. To avoid this, a method with the following body in each of the `CoordinateBoundObjectsManager` classes will run before the zoom:

```
    /// BuildingManager.cs as example

    public override void OnZoomChange() {
        foreach (CoordinateBoundObject building in GameObjectsInScene.Values) {
            building.gameObject.transform.SetParent(null, false);
            building.gameObject.SetActive(false); // simply hide it rather than destroy
        }
    }
```

By releasing the game object's transform from the map tile hierarchy, the game object will not be deleted.

## Drop down lists in UI

- Each of the drop down lists in the UI, except for the one for SCCC prefabs, contains the names of the game objects of a specific type, namely building, polygon and pinned location. There is a manager script attached to each drop down element that handles the addition and removal of list items. 

diagram

- The `DropdownManager` classes are accessible to their counterparts in `CoordinateBoundObjectsManager`. In a `CoordinateBoundObjectManager`, when a new map game object is loaded, its name will be added to the drop down list. 

- In contrast to the addition of items to the drop down, the deletion of a drop down item for deletable objects such as polygons and pinned locations is handled by the object that gets deleted. The `DeleteOnVoice` component attached to deletable objects will raise `OnBeforeDelete` event, which can invoke the clean-up methods that deletes its name from the list.

## Gestures 

There are three components that can be attached to a game object to enable interaction via gestures.

1. `Movable.cs` for translation using manipulation gestures

2. `Rotatable.cs` for rotation using navigation gestures

3. `Scalable.cs` for scaling using manipulation and/or navigation gestures

These components can register with `GestureManager.cs`, a singleton class which is the actual listener of user gestures, by passing their reference. Gesture Manager will then receive the gesture events from the user and pass it on to `Movable`, `Rotatable` or `Scalable` component whichever is in use. By having a single class listening to user gestures, we can make sure that no two objects become the receivers of gesture inputs at the same time. 

## Drawing of polygons

- `DrawingManager.cs` is the class responsible for handling the drawing of a polygon. Entering the *Drawing Mode* will change the cursor to a sphere from the normal ring while the map object is gazed at the user. A point to note is that the current `CustomObjectCursor.cs` script does not detect the change in focused object; it detects a much broader change as described in `CursorStateEnum`.The way we tell when the user focus enters or exits the map object is actually by attaching `IFocusable` component to the map object itself and making the map object notify the cursor about the gaze state. This is clearly a hack and thus a better implementation may be desirable as this project scales up.

- The triangulation of polygon is handled by `TriangleNet` library, whose dll can be found in `Assets` folder. Due to the fact that the `TriangleNet` source code imported by Mapbox SDK has been customized to suit their own need, it cannot be used the same way as the original `TriangleNet`. This is why we have two copies of `TriangleNet` in our project.

## What's next?

The following features may be worth considering when extending this application.

1. Downloading building information from a database server at run-time

2. Overlaying our master plan by customizing layer on Mapbox and using MeshFactory

3. Custom culling on the map: using layer masks such as `VisibleTiles` and `InvisibleTiles` is all-or-nothing solution in that a object can either be visible or invisible. As implemented in **HoloMaps by TaqTile** ([see video](https://www.youtube.com/watch?v=8gpuYzWVP9w)), a better solution would be to limit the map rendering to a specific area and allow objects to be partially invisible, since this allows smoother panning and scaling of the map.

4. Input box to search for locations, jump to a particular coordinate

5. Collaboration (if another MR device is available)

6. Saving data onto hard disk

7. Measurement tools?

## Voice command recognition

### Global voice commands

`GlobalVoiceCommands.cs` class is responsible for listening to **global** voice commands, those of which that do not require a particular object in gaze focus. This includes commands such as "Move map".

### Local Voice commands

Where we want a particular voice command to be valid only for a particular object, we will have individual game object scripts implement "ISpeechHandler.cs" interface. This way, only when that object is the target of user gaze, the voice command will be recognized.

## Voice command Recognition

https://developer.microsoft.com/en-us/windows/mixed-reality/unity_development_overview


In the latest `HoloToolkit`, voice command recognition is very easy to set up.

1. Look for `SpeechInputSource.cs` script and attach it to a game object used as a manager that will exist for the entire duration of the application. 

2. Then, list all the voice commands that you will want your application to recognize, as shown below:

3. Now all you need to do is to implement `ISpeechHandler.cs` interface in your game object script.

