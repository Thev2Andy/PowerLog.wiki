# How to implement PowerLog?
> [!IMPORTANT]
> The wiki is no longer being maintained, and is now kept as historical reference. (And will be removed in the future.)

   Implementing PowerLog into your VS project:

   1) Get the PowerLog binaries, either by compiling it yourself / downloading it from the Releases tab, or aditionally, get the CSPROJ files.
   
![PowerLog Binaries](https://user-images.githubusercontent.com/85254326/150147928-05b58d0f-49a1-4e24-8227-4051e18d71ea.png)

   2) Open your VS project, go to Dependencies -> Add Project Reference -> Browse and select the PowerLog DLL. This step may differ depending on what you're using.

![PowerLog Dependency](https://user-images.githubusercontent.com/85254326/150148489-16d8be56-d23c-41ca-a1b1-1dcb4c2fa29a.png)

   3) To be able to use PowerLog in your class, add the namespace.

   ```cs
   using PowerLog;
   ```

   4) You might want to configure PowerLog's LogSession / Logger system, so it's probably a good idea to see the [API Reference](https://github.com/Thev2Andy/PowerLog/wiki/API-Reference).

   By default, there is no visual feedback of the logging system, to do that you can subscribe to the [`OnLog`](https://github.com/Thev2Andy/PowerLog/wiki/API-Reference#onlog-eventhandlerlogeventargs) event, and depending on your preference, you might want to turn off writing logs to the PowerLog log file.

   