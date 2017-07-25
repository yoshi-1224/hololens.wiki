# User Guide

## At Start
- When the scene is loaded, you will see a floating flat map that follows your gaze. You can place this map by doing a tap motion. If you want to re-position the map, simply use "Move map" voice command.

## Interactivity of buildings
When your gaze is focused on one particular building, that building will emit some light and become relatively brighter compared to other ones. Use this feedback to which object is in focus.
- The following table summarizes how you can interact with building models on the map.

|Voice Command  | Use  |
|---|---|
| Rotate  | allows that object to be rotated with navigation gestures
| Position | allows that object to be positioned in xy directions with manipulation gestures |
| Show info  | shows a table displaying information about that object  |
| Hide info  | hides, if any, table that the object is displaying |

- Whenever you gaze on the same building for a few seconds, a guide object will pop up. This will list the above voice commands should you need a refresher.

## Map tools
- Between you and the map object, you should see a button named "Map Tools". A click on this button will display various user interface objects with which you can perform some actions on the map.

### Panning
- Simply tap on any of the four pan buttons to move the map in that direction. The center coordinates of the currently-visible map is displayed next to the pan buttons for your reference.

### Zooming
- Simple tap on either the zoom-in / zoom-out button. Any objects on the map will be scaled accordingly.
- You will also be able to see the current zoom level, as well as the scaling of the map in comparison with the real-world size of the map and the buildings.

### Instantiation of a polygon
- On the map tool, you should be able to see a "Polygon" button. By clicking this button, you can enter ***Drawing Mode**. During **Drawing Mode**, whenever your gaze is on the map object, the cursor will show a small sphere instead of a ring.
- You may do a tap motion while the small sphere is shown to confirm one of the vertices of the polygon you will to instantiate.
- Once you have confirmed the vertices of the polygon by performing the above step multiple times, take a look at the first point you have placed. You should see a message like "Click to enclose this polygon". Click to instantiate the polygon.
- A polygon you have created will behave in a similar fashion to all other existing buildings. You may click on the polygon to display its name and information on the center coordinates.

#### Polygon-specific features
A user-instantiated polygon can perform the following additional features:
1. Display its base area and height.
2. Scale its height (i.e. scaling along y-axis) and estimate the number of storeys based on that height (where 1 storey = 5m)
3. Delete itself via "Delete" voice command.

### Bookmarking a location
- With the gaze on a specific point on the map, you may use "Save coordinate" voice command to pin that location. A pin object will be instantiated and this location will be saved in the "Pinned-location" dropdown so that you can select and come back to that location later.
- You can delete any of these pins by using the "Delete" voice command.

### Dropdown lists in Map Tools
There are currently 4 dropdown lists that you can interact with. These are:
1. Buildings-in-scene dropdown
2. Polygons dropdown
3. Pinned-location dropdown
4. Prefabs dropdown

- For dropdowns 1-3, you can simply select an item to move the map to the coordinates of that item.

### Instantiation of building models
- For Prefabs dropdown, you can select a building model that you wish to bring onto the map. You can drag and drop this model onto the map. When its material color is red, it means that you cannot place where you hold it; on the other hand, if green then it is ready to be placed.
- Once the building model is placed onto the map, it will be fixed in that coordinate and act the same way as other existing buildings except for the fact that you can delete it.

## Summary of voice commands
The following table summarizes the possible voice commands and to which objects they apply (i.e. at which objects the user has to be gazing at for the command to take effect)

|Voice Command   | Listener object(s)  | Use  |
|---|---|---|
| Move map  |   | have the map in "Placing Mode" where it follows user's gaze and can be placed with a tap gesture  |
| Rotate  | buildings, polygons  | allows that object to be rotated with navigation gestures
| Position | buildings, polygons  | allows that object to be positioned in xy directions with manipulation gestures |
| Show info  | buildings, polygons  | shows a table displaying information about that object  |
| Hide info  | buildings, polygons  | hides, if any, table that the object is displaying |
| Street view  | map  | scales the map in 1-1 scale and moves the user to the gazed placed |
| Exit | | exits the street view |
| Scale | polygons | allows the polygon to be scaled in y-direction with manipulation gestures |
| Delete | prefab models, polygons, location pins | deletes that object from the scene |
| Save coordinate | map | pins that coordinate and stores into the "pinned location" dropdown |
| Cancel | | cancels the drawing of polygon |