# Additional features

## IConsole interface
If you need logging not only outputted into a file but also into your application, you can do so with the IConsole interface.
For our example we will assume that we've already initialized our primary logger somewhere else and take a simple WPF control with a TextBlock (Name: "txt_log") inside.

First of all the class which will serve as an output needs to implement the IConsole interface:
```csharp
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
```csharp
public SomeControlClass()
{
    Logger.Default.AttachedConsole = this;
}