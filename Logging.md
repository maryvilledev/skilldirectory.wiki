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
