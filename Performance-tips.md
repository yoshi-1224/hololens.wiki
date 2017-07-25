# How to improve the performance

Hololens is a portable, standalone device, and therefore its specs are relatively weaker compared to devices such as PCs: for example, Hololens only has 2GB RAM while your PC may have 8GB or even 16GB. 

There are LOTS of tricks that you should make use of in order to optimize the performance of your application when it runs on Hololens. These are some of the tips I have found out through online research and that you will want to follow (These are NOT Hololens-specific, but applies to any Unity application in general)

1. Cache references to gameObjects and components if you need to access them frequently
- This means that you should minimize the number of calls of APIs such as `GetComponent<T>()`, `GameObject.Find(name)`. Rather than calling them continuously, simply make a `private` variable that keeps the reference to the gameObject or component.

2. Preload and pool frequently-used objects, and recycle them
- Calls to `Instantiate(gameObject)` and `Destroy(gameObject)` are expensive, as they involve memory allocation. Rather than creating objects on the fly, you can instantiate and `setActive(false)` a bunch of them at the start of the application. And when you want to display these objects to the user, simply poll an inactive one from this list and `setActive(true)`.
- When you don't need the object anymore, rather than destroying the object just `setActive(false)` and put it back in the list.
- This is a technique known as ['Object Pooling'](https://en.wikipedia.org/wiki/Object_pool_pattern). 

3. Use Coroutines
- Coroutines are functions that can stop its execution at some point and resume at the next time interval (be it next frame or after some seconds). When you need to perform a heavy computation, you should use Coroutine.

4. Use FIFO queues
- This might be an alternative to Coroutines: the idea is that you will want to distribute work across several frames. Using FIFO queues, you can perform particular tasks (such as instantiating objects) one by one each frame.

For more information, refer to links such as 

- [Performance Recommendations for Hololens App](https://developer.microsoft.com/en-us/windows/mixed-reality/performance_recommendations_for_hololens_apps)

- [Performance Recommendations for Unity](https://developer.microsoft.com/en-us/windows/mixed-reality/performance_recommendations_for_unity#use_the_fastest_quality_settings)