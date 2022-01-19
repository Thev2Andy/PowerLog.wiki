# Logger.cs API
## • Methods

### Logger.Log ``Method``
• Definition
   
Calls a log, sent over to the ``OnLog`` event, and saves it in a log file. (optional)
```cs
public static void Log(string LogMessage, LogType MessageType, bool Timestamp, object LogSender)
```

• Parameters
   
### LogMessage ``string``

The message of the log.

___

### MessageType ``LogType``

The type of the log.
   
___

### Timestamp ``bool``

Timestamp this log in the file?

___

### LogSender ``object``

The sender of the log. (Only used when passing the reference to ``LogEventArgs``)

___
___

## Fields
### Logger.OnLog ``EventHandler<LogEventArgs>``
```cs
public static event EventHandler<LogEventArgs> OnLog;
```
Invoked on ``Log()`` call.

___

### Logger.WriteInLogFile ``boolean``
```cs
public static bool WriteInLogFile = true;
```
Toggle writing logs to a file, stored next to the caller assembly.