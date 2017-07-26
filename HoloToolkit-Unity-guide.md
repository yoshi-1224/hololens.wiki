# HoloToolkit-Unity Guide

The HoloToolkit is a collection of scripts and components, developed by Microsoft, intended to facilitate the development of holographic applications targeting Windows Holographic.

What HoloToolkit-Unity offers:
- Custom menu items in Unity Editor that offers shortcuts to set scenes and player settings suitable for Hololens, as well as to start up a server for view sharing
- Ability to simulate user inputs in Unity Editor (Unity Editor does not natively support this. HoloToolkit therefore offers a set of editor scripts to simulate the movement of camera and gesture inputs)
- Template materials, scripts and prefabs you can directly use and/or build on to enable Hololens features such as input handling, spatial mapping and sharing.


There is a detailed README and wiki for each of the HoloToolkit components on their [HoloToolkit Github page](https://github.com/Microsoft/HoloToolkit-Unity). Here, I will break this information down and explain the most fundamental parts of HoloToolkit in order to accelerate your learning.


## User Input processing
- Input Manager is the class responsible for listening to input state changes and notify the objects that are listening to particular inputs. Note that Input Manager class was not mentioned in HoloAcademy as it came with the most recent release of HoloToolkit (May 2017).
- For more information, please refer to [this README](https://github.com/Microsoft/HoloToolkit-Unity/blob/master/Assets/HoloToolkit/Input/README.md).

## Types of user inputs

There are many different types of user inputs (and events they raise). The most important ones include:
1. Gaze: `OnFocusEnter` and `OnFocusExit`
2. Voice commands: `OnSpeechKeywordRecognized`
3. Gestures: `Manipulation` and `Navigation`, `OnInputClicked`, `OnInputDown`, `OnInputUp`

#### Navigation vs. Manipulation
Both manipulation and navigation gestures involve the action of **drag and drop**, where the user taps on an object and moves his hand before releasing the object. However, the event data passed on to the handlers are different, and you must choose the most appropriate form of gesture for a given interaction with an object. The difference between the two are as follows:

- For manipulation events, you will receive `Vector3 CumulativeDelta` that indicates the current position of user's hand. On the other hand, for navigation events you will receive `Vector3 NormalizedOffset` that tells the offset of user's hand relative to some reference point (i.e. center)

> Navigation is like a joystick. The data is always between -1 and 1 (inclusive), representing the position on each axis. For example, if you start the gesture and move to the right, the reading (NavigationUpdated event) of the X axis might be 0.5. Moving further left will eventually max at 1.0, regardless of how much further you move your hand.

> Manipulation is similar to a mouse. The data returned is the cumulative distance travelled on each axis. The further your move your hand (ManiupulationUpdated event) to the right, the higher the X axis value will become.  [From MR forum](https://forums.hololens.com/discussion/7235/difference-between-navigation-and-manipulation)

- `Vector3 CumulativeDelta` comes as a world space vector, while `Vector3 NormalizedOffset` comes as a vector in camera space (relative to the user).
- The way you typically process `Vector3 CumulativeDelta` is you take the difference with the previous `CumulativeDelta` to get the movement of user's hand, and then use this vector to calculate how much the object should move etc. For example,

```
    public void PerformTranslationUpdate(Vector3 cumulativeDelta) {
        Vector3 moveVector = cumulativeDelta - previousManipulationPosition;
        previousManipulationPosition = cumulativeDelta; // save the current CumulativeDelta as previous one
        transform.position += moveVector; //move the object as much as the user's hand has moved
    }
```

**Important**: HoloToolkit does NOT simulate navigation gestures but only manipulation gestures in Unity Editor. If you wish to test your navigation gestures you must either use the emulator or actually deploy on Hololens.

### How to make your objects listen to input state changes
Inside `HoloToolkit.Unity.Input` namespace, there are many types of interfaces, each corresponding to a particular user input such as gaze, voice and gestures. For example,
- `IInputClickHandler` that implements `OnInputClicked`
- `ISpeechHandler` that implements `OnSpeechKeywordRecognized`
- `IManipulationHandler` and `INavigationHandler` that listen to manipulation and navigation events, respectively
- `IFocusable` that implements `OnFocusEnter` and `OnFocusExit`

All you have to do is to make your gameObject script implement these interfaces and inside the methods define how you would like to process the event data. You will not have to write code to listen to events as this is handled by `InputManager`.

## Common problems encountered

1. User input events raised by InputManager gets propagated to the ancestors.
- This can be an issue when both the child and its parent implement an event handler for the same event. For example, imagine a situation where you have a set of buildings on a map. Say you want to enable the following feature: when you click on a building, it displays information on that building, while clicking on the map will allow the map to be re-positioned. In order to do this, both the map object as well as the building objects would implement the interface `IInputClickHandler`. The problem is that if you set the building objects as the child of the map object, it is POSSIBLE that when you click on a building the event handler for the map is also invoked.
- **Solution**: dynamically change the parent-child relationship between gameObject transforms. For example, while the map is being placed, since you want the buildings to follow the map you can set the buildings as children of the map. Once the map is placed, you can now make the buildings become sibling of the map object.

2. HoloToolkit HandControl scripts occasionally throw `NullPointerException` when simulating the application in Unity Editor:
- **Solution**: they sometimes do when your application does not start or end smoothly. Just ignore this (these scripts will not be used when running on Hololens anyways)

3. My game object does not listen to inputs even though I have attached a script that implements the appropriate interface
- **Solution**: Your game object must have some Collider component so that it can be a target of gaze. Otherwise, the Input Manger is not able to recognize the object.

3. Unity UI elements are awkward to deal with on Hololens
- No Solution for this yet. Wait for updates

## Spatial Mapping
- Please refer to [Academy 230](https://developer.microsoft.com/en-us/windows/mixed-reality/holograms_230)











