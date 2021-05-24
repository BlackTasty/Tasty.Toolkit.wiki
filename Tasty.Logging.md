The Tasty.Logging library offers simple logging capabilities and the option to attach a class to the Logger, which acts as a console for the output. (Useful in UI applications with built-in consoles)

# Getting started
First of all you'll need the dependency. You can either download and build this repository yourself or pull it from NuGet (recommended):

`Install-Package TastyApps.Core.Logging -Version 1.0.2`

Enabling logging in your application is very simple to use. All you need to get started is this line of code:
```
Logger.Initialize();
```

Notice that you don't need to call Initialize() if you don't plan to supply it with any parameters. Simply calling "Logger.Default" will initialize a new logger if none exists.

By default the library saves the log file under "[EXE_PATH]/Logs/log.log", where EXE_PATH is the path to your executable. If you wish to change the file name, pass a string variable with the desired name.
```
Logger.Initialize("super_duper_log.log");
```

Also if you wish to have multiple instances of a logger, generate a new Logger object like this and save it as a variable:
```
public class SomeClass
{
    Logger additionalLogger;

    public SomeClass()
    {
        additionalLogger = new Logger("log_additional.log", false, false);
    }
}
```
The two boolean variables passed after the file name control if the log should have a session id and if the log file should be regenerated after initialization.

## Logging lines
By now you should have your logger ready, so the only thing left to do is log some stuff! For this the Logger class exposes multiple methods for this, each with it's own use case. In the code below are some of the methods described.
```
public class SomeClass
{
    public SomeClass()
    {
        // Initialize primary logger
        Logger.Initalize();

        // Log a string with default type "INFO"
        // Log output: [ INF ] 24.05.2021 - 22:36:15.806: Foobar
        Logger.Default.WriteLog("Foobar");

        // Log a string with defined type "WARNING"
        // Log output: [ WRN ] 24.05.2021 - 22:36:15.806: Foobar
        Logger.Default.WriteLog("Foobar", Log.WARNING);

        // Log a formatted string with string format parameters
        // Log output: [ INF ] 24.05.2021 - 22:36:15.806: Foo: FirstParam (Bar: SecondParam); ThirdParam: True; FourthParam: 35
        Logger.Default.WriteLog("Foo: {0} (Bar: {1}); ThirdParam: {2}; FourthParam: {3}", "FirstParam", "SecondParam", true, 35);

        try
        {
            throw new IOException("Foobar");
        }
        catch (Exception ex)
        {
            // Log a string with exception
            // Log output: [ WRN ] 24.05.2021 - 22:36:15.806: [IOException] Log message - Exception thrown in method "Void .ctor()": Foobar (Class "Tasty.Samples", Line 57)
            Logger.Default.WriteLog("Log message", ex);
        {
    }
}
```

***

# Configuration
The Logger class exposes some property fields which can be set:
- AttachedConsole (IConsole): See Additional features - IConsole interface. *Default: null*
- DisableLogging (bool): Disable logging altogether when set to true. *Default: false*
- LogToAttachedConsole (bool): Log entries are additionally logged to an attached console (if any is attached). *Default: true*
- AddIdentifierToConsole (bool): Should prefixes like [INF], [DBG], etc be attached to strings logged to the attached console? *Default: false*

Also the static class "LoggerSettings" exposes multiple fields, which control identifier tags, timestamp format, etc:
- IDENTIFIER_INFO: The string representation of "LogType.INFO". *Default: "[ INF ]"*
- IDENTIFIER_WARN: The string representation of "LogType.WARN". *Default: "[ WRN ]"*
- IDENTIFIER_ERROR: The string representation of "LogType.ERROR". *Default: "[ ERR ]"*
- IDENTIFIER_FATAL: The string representation of "LogType.FATAL". *Default: "[ FAT ]"*
- IDENTIFIER_DEBUG: The string representation of "LogType.DEBUG". *Default: "[ DBG ]"*
- IDENTIFIER_VERBOSE: The string representation of "LogType.VERBOSE". *Default: "[ VRB ]"*
- IDENTIFIER_CONSOLE: The string representation of "LogType.CONSOLE". *Default: "[ CON ]"*
- TIMESTAMP_FORMAT_DATE: How the date in a log line should be represented. (see [DateTime.ToString() format](https://docs.microsoft.com/en-us/dotnet/api/system.datetime.tostring?view=net-5.0) *Default: "dd.MM.yyyy"*
- TIMESTAMP_FORMAT_TIME: How the time in a log line should be represented. (see [DateTime.ToString() format](https://docs.microsoft.com/en-us/dotnet/api/system.datetime.tostring?view=net-5.0) *Default: "HH:mm:ss.fff"*
- TIMESTAMP_FORMAT_SEPARATOR: The separator used between date and time in a log line. *Default: "-"*
- SHOW_LOG_NAME: Affects only output to AttachedConsole! Controls if the file name should be printed before the log line if not the primary logger

***

# Additional features

## IConsole interface
If you need logging not only outputted into a file but also into your application, you can do so with the IConsole interface.
For our example we will assume that we've already initialized our primary logger somewhere else and take a simple WPF control with a TextBlock (Name: "txt_log") inside.

First of all the class which will serve as an output needs to implement the IConsole interface:
```
public class SomeControlClass : UserControl, IConsole
{
    public SomeControlClass()
    {
        InitializeComponent();
    }

    public bool VerboseLogging()
    {
        // If true is returned, the Logger class will also log lines with the "VERBOSE" flag
        return false;
    }

    public void WriteString(string str, LogType type)
    {
        // This method is called every time the Logger class logs a new line
        // Implement the actual code to, for example, add the logged line to a TextBlock in the UI
    }
}
```

After that we just need to set the "AttachedConsole" property in our primary logger to the control and we are basically done!
```
public SomeControlClass()
{
    Logger.Default.AttachedConsole = this;
}