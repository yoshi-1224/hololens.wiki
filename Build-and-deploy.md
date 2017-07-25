# Build and Deploy procedures
- You will be using Visual Studio to build and deploy a Hololens application, as it is part of UWP (Universal Windows Platform). In case you may not have been aware, Hololens runs Windows 10!

## Steps
1. You will of course first build your "App" VS solution inside Unity.
> Either use **ctrl+b** shortcut or go to **files -> build settings** in Unity. You will then have to follow the settings shown in the picture below:

![unity build setting](d)

2. Make a random folder (say **App**) to save your application into. Then simply click **build**
3. Once the build is successful, a File Explorer/Finder view should pop up. If this did NOT happen, then do check the Unity console to see if there was any error during the build. You can also tell that your build was not successful by looking into the **app** folder as there will be missing folders/files; the following picture illustrates what kind of things should be put into the **app** folder by Unity. 

![inside app folder](app)

4. Select the `.sln` file to open it with Visual Studio. Now connect the Hololens to your PC and get ready to build and deploy.
> On a side note, if you would like to change the name of the application to something cooler, then inside Unity, go to **Edit -> Project settings -> Player**, to get to the following section in the inspector. Here, you can assign the name of the application which will be shown on Hololens.

![player setting](inspector)

5. All you have to do once you are in Visual Studio is to select the following options in the top bar and use **ctrl+F5** or select **Debug -> Start Without Debugging**. Build and deploy should then start.

![visual studio bd setting](VS build)

> Please, please do not forget to set the build setting from **Debug** to **Release**. This makes a HUGE difference in the performance of your application.

### Notes
- Sometimes the deploy in Visual Studio fails; this is perfectly normal. Should this happen, just select **Start without Debugging** to deploy once again. It should succeed in the second time.
- More occasionally than above, you might get the following error EVEN THOUGH Hololens is connected to PC:

![device not found error](device not found error)
In this case, you will have to restart your computer. This solution also applies to when you want to use **Mixed Reality Capture** on your browser but get the **Access denied** error.
- **.NET** version used for Unity 5.6 is still at 3.5. Should you wish to import a 3rd-party C# library to your application, you will have to build the dll with .NET 3.5 as the target.





 
