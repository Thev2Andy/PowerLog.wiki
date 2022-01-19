# Logger Class API
The class used for writing logs.
 
## • Methods

### Logger.Log ``Method``
• Definition
   
Calls a log, sent over to the ``OnLog`` event.
```cs
public static void Log(string LogMessage, LogType MessageType, bool SaveLogToFile, bool Timestamp, bool TriggerLogEvent, object LogSender)
```

• Parameters
   
### LogMessage ``String``

The message of the log.

___

### MessageType ``LogType``

The type of the log.
   
___
### SaveLogToFile ``Bool``

Save this specific log to the log file?

___

### Timestamp ``Bool``

Timestamp this log in the file?

___
### TriggerLogEvent ``Bool``

Trigger the ``OnLog`` event?

___

### LogSender ``Object``

The sender of the log. (Only used when passing the reference to ``LogEventArgs``)

___

### Logger.SaveLogToFile ``Method``
• Definition
   
Saves the entire log in a file.
```cs
public static void SaveLogToFile(object Sender, EventArgs Args)
```

• Parameters
   
### Sender ``Object``

The event sender.

___
### Args ``EventArgs``

The arguments of the event.

___

### Logger.LogException ``Method``
• Definition
   
Used internally to log unhandled exceptions.
```cs
public static void LogExceptions(object Sender, UnhandledExceptionEventArgs ExceptionArgs)
```

• Parameters
   
### Sender ``Object``

The event sender.

___
### ExceptionArgs ``UnhandledExceptionEventArgs``

The arguments of the unhandled exception event.

___
___

## Fields / Properties
### Logger.OnLog ``EventHandler<LogEventArgs>``
```cs
public static event EventHandler<LogEventArgs> OnLog;
```
Invoked on ``Log()`` call.

___

### Logger.WriteInLogFile ``Bool``
```cs
public static bool WriteInLogFile = true;
```
Toggle writing logs to a file, stored next to the caller assembly.

### Logger.LogExceptions ``Bool``
```cs
public static bool LogExceptions = true;
```
Enable auto-logging of unhandled exceptions?

___
### Logger.Initialized ``Bool``
```cs
public static bool Initialized {get; private set;}
```
Determines if the Logger has been initialized.

___

### Logger.EntireLog ``String``
```cs
public static string EntireLog {get; private set;}
```
Stores all logs, called from the start of the application until now.

____
____

# LogEventArgs Class API
Log Event Arguments holder.

## Fields / Properties

### LogMessage ``String``
• Definition

The message of the log.
```cs
public string LogMessage;
```

___

### MessageType ``LogType``
• Definition

The type of the log.
```cs
public LogType MessageType;
```

___

### LogTime ``DateTime``
• Definition

The time the log was sent at.
```cs
public DateTime LogTime;
```

___

### Timestamped ``Bool``
• Definition

Is the log timestamped?
```cs
public bool Timestamped;
```
____

### LogSender ``Object``
• Definition

The sender of the log.
```cs
public object LogSender;
```

___
___

# LogType Enum
Log type enumeration.

## Fields / Properties

### Info
___
### Warning
___
### Error
___
### Fatal
___
### Null