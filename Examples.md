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
            LogSession.WriteInLogFile = true;
            LogSession.CacheClearInterval = 0.05f;
            LogSession.Initialize();

            Log:
            Logger.Log("Hello PowerLog!", LogType.Null, false, false, true, null);
            System.Threading.Tasks.Task.Delay(1);

            goto Log;
        }

        public static void OnLog(object sender, LogEventArgs logEventArgs)
        {
            Console.WriteLine(logEventArgs.LogMessage);
        }
    }
}
```

More examples coming soon!