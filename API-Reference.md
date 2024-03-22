## Warning!
This documentation is outdated! Last version: 1.1.5

> [!IMPORTANT]
> The wiki is no longer being maintained, and is now kept as historical reference. (And will be removed in the future.)
___

# Logger Class API
The class used for writing logs.
 
## • Methods

### Log ``Method``
• Definition
   
Calls a log, sent over to the ``OnLog`` event.
```cs
public static void Log(string, LogType, bool, bool, bool, object)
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

### SaveLog ``Method``
• Definition
   
Saves logs in a file.
```cs
public static void SaveLog(object, EventArgs)
```
___

### ClearLog ``Method``
• Definition
   
Saves logs in a file.
```cs
public static void ClearLog(bool, bool)
```

• Parameters
   
### DeleteFile ``Bool``

Delete the log file?

___
### InvokeClearEvent ``Bool``

Invoke the ``OnClear`` event?

___
___

## • Fields / Properties
### OnLog ``EventHandler<LogEventArgs>``
```cs
public static event EventHandler<LogEventArgs> OnLog;
```
Invoked on ``Log()`` call.
___
### OnClear ``EventHandler<EventArgs>``
```cs
public static event EventHandler<LogEventArgs> OnClear;
```
Invoked on ``ClearLog()`` call.
___
___

# LogSession Class API
Holds information regarding the current logging session.

## • Methods

### Initialize ``Method``
• Definition
   
Initializes the LogSession, Logger and the cache cleaner.
```cs
public static void Initialize()
```
___
### ClearCache ``Method``
• Definition
   
Clears the log cache, releasing memory and saving the cached logs in the log file.
```cs
public static void ClearCache()
```
___
___
 
## • Fields / Properties

### Initialized ``Bool``
```cs
public static bool Initialized { get; internal set; }
```
Toggle writing logs to a file, stored next to the caller assembly.
___
### LogCache ``String``
```cs
public static string LogCache {get; internal set;}
```
Stores all logs called since last clear/autoclear.

### LogExceptions ``Bool``
```cs
public static bool LogExceptions = true;
```
Enable auto-logging of unhandled exceptions?

___
### LogPath ``String``
```cs
public static string LogPath;
```
The path to the log file.

___
### LogFileName ``String``
```cs
public static string LogFileName;
```
The name of the log file.

___
### LogFileExtension ``String``
```cs
public static string LogFileExtension;
```
The file extension of the log file.

___

### AutoCacheClear ``Bool``
```cs
public static bool AutoCacheClear = true;
```
Is the log session clearing the log cache? (Unless manually cleared, disabling this will cause memory leaks in managed code.)
___

### CacheClearInterval ``Float``
```cs
public static float CacheClearInterval {get; private set;}
```
The interval between cache clear calls.
___

### LoggingStripped ``Bool``
```cs
public static bool LoggingStripped {get; private set;}
```
Is the "-nolog" launch parameter active?

____
____

# LogEventArgs Class API
Log Event Arguments holder.

## • Fields / Properties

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

## • Fields / Properties

### Info
___
### Warning
___
### Error
___
### Network
___
### Fatal
___
### Null