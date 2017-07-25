# Things you want to learn before you get started

I suggest you do the following if you were a beginner in Unity and/or C# and/or Hololens.

1. Go through [Unity Manual](https://docs.unity3d.com/Manual/index.html). This only scratches the surface of how Unity Game Engine functions, but it is enough to get you started. In particular, learn the following in depth:

- [Execution order of event functions](https://docs.unity3d.com/Manual/ExecutionOrder.html). This includes the most important Unity APIs such as `Awake()`, `Start()`, `Update()` and `OnEnable()

- The relationship between prefabs/gameObjects, materials and shaders

- APIs related to components, such as `GetComponent<>()` and `GetComponentInChildren<>()`

- The meaning of transform-related words such as "World space" and "Local Space" and how to convert a point/vector back and forth between them.

- Colliders, which are actually what enables objects to be the target of user's gaze.

- [Coroutines](https://docs.unity3d.com/Manual/Coroutines.html)

2. Go through [HoloAcademy](https://developer.microsoft.com/en-us/windows/mixed-reality/academy), a series of tutorials provided by Microsoft that covers how to respond to user inputs including gaze, gestures and voice commands, as well as how to utilize Hololens's capabilities such as spatial mapping and networking.
> Note that the content covered in sections for gaze, gestures and voice inputs are outdated, as they use the old `Holotoolkit` APIs and classes. For example, the most recent `Holotoolkit` contains `InputManager` class that handles the bulk of user input captures. However, the tutorials will still be useful for beginners to learn how to **process** information on user input.

> In order to learn how the most recent `Holotoolkit` is structured, you should take a look at their [Github repository](https://github.com/Microsoft/HoloToolkit-Unity)

3. C# language and .NET framework features. Learn in particular:

- How to use C# events. This includes syntax such as `Action` and `delegate`. I found [this tutorial](http://www.paulrohde.com/events-eventhandler-or-action/) useful.

- The meaning of `[Serializable]` and `[SerializeField]` (The latter is actually a part of UnityEngine dll)

- how to [extend existing classes and structs](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/extension-methods)













