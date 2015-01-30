Loop Processor
===============

It's pretty common for me to have to create a windows service that does some task on a loop.  (Update a database table every 5 hours, or refresh a cache every 20 minutes ect).  This is relatively easy with the Topshelf project (google it).

The loop processor makes it easier to do just that.

Here is an example console app that logs the time every hour.


```csharp
namespace EasyServices
{

    static void Program()
    {
        //topshelf initialization code
        HostFactory.Run(x =>
        {
            x.Service<TimePrinter>(s =>
            {
                s.ConstructUsing(i => new TimePrinter());
                s.WhenStarted(ts => ts.Start());
                s.WhenStopped(ts => ts.Stop());
            });

            x.RunAsLocalSystem();

            //this desc will show up next to the service in the services.mmc
            x.SetDescription("Logs the time every hour");
           
            //this will be the name of the service that shows up in the services.mmc
            x.SetDisplayName("TimePrinter.Processor");
            x.SetServiceName("TimePrinterProcessor");
            });
        }
     }

    public class TimePrinter : LoopProcessor
    {
         //set this to run every hour
         public override TimeSpan TimeBetweenLoops { get { return TimeSpan.FromHours(1); } }
         public override ProcessLoop()
         {
              var timeString = string.Format("The current time is : {0}", DateTime.UtcNow.ToString("O"));
              File.AppendAllLines(@"C:\time.log", new [] { timeString });
         }
     }
}
```
This will run every hour, and will log the time...it doesn't get a whole lot easier than that for c#.


###Options of the Loop Processor

**ProcessLoop** this you must provide and implementation to, this is where the actual work is done.  It will run forever until the service is stopped or throws an exception.

**TimeBetweenLoops** you must override and return a timespan.  After every process loop iteration the processor will sleep for whatever this timespan is set at.

**Start** this is the method called that starts the infinite processing loop

**Stop** this method will initiate a cancellation.  It uses cancellation tokens, so it will wait until the current processing loop is finished, and then it will exit.

**DebugLogAction** I didn't want to add a dependency on some logging framework so this action is here, you can simply supply your logging framework to this ``Action<string>`` and you'll get debug messages when the loop starts or finishes and how long it took.

```csharp
//example using log4net or Serilog (my personal preference)
DebugLogAction = logMessage => Log.Debug(logMessage);
```

**FatalLogAction** Same as above, but if this is supplied you'll get a log message of any unhandled exceptions that happen within your process loop.  Note that any unhandled exceptions will also exit the loop and shutdown the whole app after logging the error

```csharp
//example using Serilog
FatalLogAction = (logMessage, exception) => Log.Fatal(exception, logMessage);
```

