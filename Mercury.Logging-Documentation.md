###Overview

Mercury.Logging is a set of projects (Mercury.Logging.Core and Mercury.Logging.Configuration) that provide a lightweight logging solution for .NET applications.  The solution itself is very small (the combined DLL size is about 48kb).  What it offers is a lightweight framework with a number of prepackaged loggers and the ability to easily extend to support more complex scenarios.  While it lacks some of the features that are present in other, larger logging frameworks, it also avoids the complexity and thus reduces the time to market when introducing this system into a codebase.  A large number of applications will only ever use a handful of features present in most logging frameworks.  By cutting back and providing the core framework with a small number of prepackaged solutions, we can provide a solution to logging instead of one more integration problem.  Anything extra can be easily created and integrated alongside the standard library without the pain of having to learn the intricate details of a massive framework.

###Getting Started

###Loggers

The logging behavior is customized for specific scenarios by deriving from a common base class: `Mercury.Logging.Logger`.  A `Logger` defines the logging activity, where and how it will occur, and is the primary entity through which log entries flow.  Base classes often require implementation of a number of abstract properties/methods just to get the code to compile.  The `Logger` class requires just two methods: `Flush` and `WriteLog`.  Sure, there are more methods that can be overridden, but just those two methods account for a large number of common logging requirements.

The base `Logger` exposes a number of `Log` methods which accept various combinations of severity levels, event IDs, format strings, and arguments.  Additionally, and the preferred method for logging, is to use one of the methods targeting a specific severity level, such as `Debug` or `Error`.  Finally, an unformatted string can be directly written to the logger using the `Write` method.

Mercury.Logging also includes a small but powerful set of loggers in its standard library.
* `CompositeLogger` - Can roll-up a number of hosted loggers, logging to each one in a round-robin fashion.
* `ConsoleLogger` - Like it sounds.  This logger logs to the console using `Console.Write`.
* `DurableLogger` - Provides a durable log by serializing writes on the primary logger to disk .
* `FileLogger` - Writes log entries to a text file.
* `MemoryLogger` - An in-memory logger that can overwrite the oldest values when its buffer size is exceeded.
* `PersistentLogger` - Maintains an in-memory redundancy mechanism for a primary logger, ensuring that logs will be kept in-memory until they can be written to the log source.

###Filtering

Filtering the log entries can be accomplished in two ways.  The first mechanism sets the `SeverityThreshold` on the logger.  If a log entry is passed with a lower severity level is passed to that logger, it will not be written.  A more flexible option for complex filtering scenarios is to provide a custom filter by subclassing `LogFilter`.  By default the `PassFilter` is used for new `Logger` instances.

###Formatting the Output

###Customizing & Extending