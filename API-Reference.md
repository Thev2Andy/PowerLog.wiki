# Logger Class API
The class used for writing logs.
 
## • Methods

### Logger.Log ``Method``
• Definition
   
Calls a log, sent over to the ``OnLog`` event, and saves it in a log file. (optional)
```cs
public static void Log(string LogMessage, LogType MessageType, bool Timestamp, object LogSender)
```

• Parameters
   
### LogMessage ``String``

The message of the log.

___

### MessageType ``LogType``

The type of the log.
   
___

### Timestamp ``Bool``

Timestamp this log in the file?

___

### LogSender ``Object``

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

### Logger.WriteInLogFile ``Bool``
```cs
public static bool WriteInLogFile = true;
```
Toggle writing logs to a file, stored next to the caller assembly.

____
____

# LogEventArgs Class API
Log Event Arguments holder.

## Fields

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

## Fields

### Info
___
### Warning
___
### Error
___
### Fatal
___
### Null