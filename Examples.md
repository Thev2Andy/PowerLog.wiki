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
            Logger.Log("Press Space to begin..", LogType.Null, true, false, true, null);
            if (Console.ReadKey().Key == ConsoleKey.Spacebar)
            {
                Console.WriteLine();

                while (true)
                {
                    Logger.Log("Hello PowerLog!", LogType.Null, true, false, true, null);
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
The same one found in the repository.
```cs
using System;
using PowerLog; // Again, don't forget the DLL.

namespace LogTester
{
    class Program
    {
        static void Main(string[] args)
        {
            Logger.OnLog += OnLog;

        Log:
            Logger.Log("Enter log type [Null / Info / Warning / Error / Fatal]: ", LogType.Null, true, false, true, null);
            LogType MessageType;

            switch (Console.ReadLine().ToUpper())
            {
                case "NULL":
                    MessageType = LogType.Null;
                    break;

                case "INFO":
                    MessageType = LogType.Info;
                    break;

                case "WARNING":
                    MessageType = LogType.Warning;
                    break;

                case "ERROR":
                    MessageType = LogType.Error;
                    break;

                case "FATAL":
                    MessageType = LogType.Fatal;
                    break;

                default:
                    MessageType = LogType.Null;
                    Logger.Log("Invalid choice. Log type set to Null.", LogType.Warning, true, false, true, null);
                    Logger.Log(Environment.NewLine, LogType.Null, false, null);
                    break;
            }

            Logger.Log($"Picked {MessageType}.", LogType.Info, true, false, true, null);

            Logger.WriteInLogFile = false;
            Logger.Log(Environment.NewLine, LogType.Null, true, false, true, null);
            Logger.WriteInLogFile = true;

            Logger.Log("Enter message: ", LogType.Null, true, false, true, null);
            string LogText = Console.ReadLine();

            Logger.Log(LogText, MessageType, true, true, true, null);

            Logger.WriteInLogFile = false;
            Logger.Log(Environment.NewLine, LogType.Null, true, false, true, null);
            Logger.WriteInLogFile = true;

            Logger.Log(Environment.NewLine, LogType.Null, true, false, true, null);
            goto Log;
        }

        public static void OnLog(object sender, LogEventArgs logEventArgs) 
        {
            Console.Write($"{((logEventArgs.Timestamped) ? $"[{DateTime.Now.ToString("HH:mm:ss")}] " : "")}" +
                $"{((logEventArgs.MessageType != LogType.Null) ? $"{logEventArgs.MessageType.ToString()}: " : "")}" +
                $"{logEventArgs.LogMessage}");
            
            if (logEventArgs.MessageType == LogType.Fatal) {
                Console.WriteLine();
                Logger.Log(new Exception("Example exception..").ToString(), LogType.Null, true, true, true, null);
            }
        }
    }
}
```