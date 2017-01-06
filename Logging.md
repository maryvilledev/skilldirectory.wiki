We use the [Logrus](https://github.com/sirupsen/logrus) library for handling
logging in SkillDirectory project code. 

Logrus supports six different logging levels, listed below, in order of severity
(greatest to least):

1. `log.Panic()`
2. `log.Fatal()`
3. `log.Error()`
4. `log.Warn()`
5. `log.Info()`
6. `log.Debug()`

It is possible to set the logging level with `log.SetLevel()`. This allows you
to specify the lowest severity level that you want to see output by the logger.
For example, if I call `log.SetLevel(log.Warn)`, then the threshold for a log
to be output by the logger is `Warn()`, so `log.Info()` and `log.Debug()` level
messages will not be seen in the output.

The [Logrus README](https://github.com/sirupsen/logrus#level-logging) has a 
nice summary of what each level should be used for:

```go
log.Debug("Useful debugging information.")
log.Info("Something noteworthy happened!")
log.Warn("You should probably take a look at this.")
log.Error("Something failed but I'm not quitting.")
// Calls os.Exit(1) after logging
log.Fatal("Bye.")
// Calls panic() after logging
log.Panic("I'm bailing.")
```

## Best Practices
Below is a list of general best practices for logging. This list will grow with
time.

### Don't get rid of debug logs 
Often times, when tracking down a bug in 
your code, you will need to add a bunch of print statements to track the logic
flow and state of the program. Instead of using print statements, consider
using Debug-level logs and leaving them in the code after you're done with them. 
Having these logs around may very well help you or another developer in the future.

### Log all noteworthy/substantial events
It is obviously not possible to list
every single situation in which you would want to log something, but as a rule of
thumb, whenever you do something significant in your code, make sure an Info-level
log is made. For example, whenever the request handler function receives an HTTP
request, it will log that it is handling a request along with the request's method.
Whenever a new record is made or pulled from the database, a log should be made.

These logs are important, because they serve as a window for you (and other devs)
to look into the program as it is running and see what is going on. For example,
if you are trying to make a GET request for all skills in the database, and it
isn't working, the first thing you will do is check the logger output. Did the
handler function output that it had received and was handling a request? If not,
then you can determine straightaway that your request hasn't reached the handler
function, and the problem is probably not even in your code (though that isn't
a certainty).

## Changing The Logging Level
You can currently choose to see either Debug- or Info-Level logging output when 
running the project. The logging level is specified by passing a flag to the `make`
file. By default (if no flag is specified), the logging level is set to Debug, 
so logs of all severities will be seen in the output. But, if you pass the 
`--nodebug` (no debug) flag to the `make` file, then the logging level will be 
set to Info:

```bash
./make --nodebug # Outputs logs of all severities but Debug
```

Also see https://github.com/maryvilledev/skilldirectory/wiki/Make-File#specifying-flags
