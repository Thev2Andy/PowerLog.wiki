# Examples
## Simple LogSample
```cs
using System;
using PowerLog; // Don't forget to import the DLL.

namespace LogSample
{
    class Program
    {
        static void Main(string[] args)
        {
            Logger.OnLog += OnLog;
            Logger.WriteInLogFile = false;

            Loop(); // We use async to not freze the thread between logs.

            while (true) {
                // Prevents the program from exiting.
            }
        }

        public static async System.Threading.Tasks.Task Loop()
        {
            Logger.Log("Press Space to begin..", LogType.Null, false, null);
            if (Console.ReadKey().Key == ConsoleKey.Spacebar)
            {
                Console.WriteLine();

                while (true)
                {
                    Logger.Log("Hello PowerLog!", LogType.Null, false, null);
                    await System.Threading.Tasks.Task.Delay(150);
                }
            }
        }

        public static void OnLog(object sender, LogEventArgs logEventArgs)
        {
            Console.WriteLine(logEventArgs.LogMessage);
        }
    }
}
```
___
## Complex LogTester