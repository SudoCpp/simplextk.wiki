# Logger

### Purpose

Logger is designed to log information for you to streams depending on severity.

### Severity Levels

There are 6 levels of severity.

 * On
 * Debug
 * Info
 * Warning
 * Error
 * FatalError
 * Off

 If you specify "On" when you create your logger, it will log everything for you. "Debug" is essentially the same thing. If you specify "Info" it will log everything except "Debug". If you specify "Warning" it will log every except "Debug" and "Info". They continues in the same pattern. When you specify "FatalError", it will only log "FatalError".

 To change this during runtime, you can set it using `Logger::DisplayLevel = DisplayLevel::...`

 ### Initializing the Logger

 To get the Logger up and running you will need call one of the various `CreateLogger` methods. Each `CreateLogger` will require atleast one `StreamWriter`. If you call `CreateLogger` with pointers, it will take ownership of the stream's memory management for you. If you call `CreateLogger` with references, you will still have to control the lifetime of the stream.

 ```c++
 // Create a fileWriter Stream
FileWriter* fileWriter1 = new FileWriter{"/path/to/file"};
FileWriter* fileWriter2 = new FileWriter{"/path/to/another/file"};
/* Created using a reference, you manage fileWriter1's lifetime.
Default LoggerLevel is "On" */
Logger::CreateLogger(*fileWriter1);
/* Crated using a reference, you manage fileWriter1's lifetime. 
LoggerLevel is Warning.*/
Logger::CreateLogger(*fileWriter1, LoggerLevel::Warning);
/* Created using a pointer. Will automatically delete fileWriter1 when program shuts down.
(Logger is a singleton and the lifetime is while the program is running.)
Default LoggerLevel is "On"*/
Logger::CreateLogger(fileWriter1);
/* Created using a pointer. Will automatically delete fileWriter1 when program shuts down.
LoggerLevel is "Info"*/
Logger::CreateLogger(fileWriter1, LoggerLevel::Info);

// You may want different streams depending message type.
/* Debug = fileWriter1
Info = fileWriter1
Warning = fileWriter1
Error = fileWriter2
FatalError = fileWriter2
LoggerLevel::On as a default
All passed as references so you maintain fileWriter lifetimes. */
Logger::CreateLogger(*fileWriter1, *fileWriter1, *fileWriter1, *fileWriter2, *fileWriter2);
// Same as above except not using default LoggerLevel
Logger::CreateLogger(*fileWriter1, *fileWriter1, *fileWriter1, *fileWriter2, *fileWriter2, LoggerLevel::Warning);
/* Debug = fileWriter1
Info = fileWriter2
Warning = fileWriter1
Error = fileWriter2
FatalError = fileWriter1
LoggerLevel::On as a default
All passed as pointers so pointers will be deleted at program shutdown. */
Logger::CreateLogger(fileWriter1, fileWriter2, fileWriter1, fileWriter2, fileWriter1);
// Same as above except not using default LoggerLevel
Logger::CreateLogger(fileWriter1, fileWriter2, fileWriter1, fileWriter2, fileWriter1, LoggerLevel::FatalError);
 ```

 ### Logging Messages

 Message logging is done using various static methods in Logger. `LogDebug` is for debug level messages, `LogInfo` is for info level messages, `LogWarning` is or warning level messages, `LogError` is for error level messages and `LogFatalError` is for fatal error messages.

 During runtime you can pause and unpause the logger using `PauseLogger()` and `UnpauseLogger()`. Pausing the logger does not delete any of your managed streams.

 ```c++
FileWriter* fileWriter1 = new FileWriter{"/path/to/file/"};

// Will route all streams through fileWriter1 for brevity of example.
Logger::CreateLogger(fileWriter1, LoggerLevel::On);

Logger::LogDebug("Debug Message 1");

Logger::PauseLogger();

// Will not be in log because Logger is paused.
Logger::LogDebug("Debug Message 2");

Logger::UnpauseLogger();

Logger::LogDebug("Debug Message 3");

Logger::DisplayLevel = LoggerLevel::Error;

// Will not be in log because Logger is show Error level and worse.

Logger::LogDebug("Debug Message 4");

Logger::LogError("Error Message 1");

EXIT_SUCCESS();

//fileWriter1 cleaned up as program shuts down.
 ```
 ```
 Final values in /path/to/file

 DEBUG - MM/DD HH:MM:SS AM/PM - Debug Message 1
 DEBUG - MM/DD HH:MM:SS AM/PM - Debug Message 3
 ERROR - MM/DD HH:MM:SS AM/PM - Error Message 1
 ```