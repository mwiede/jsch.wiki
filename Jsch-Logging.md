The fork includes a few built-in loggers for various frameworks, see [JplLogger (requires Java9+)](https://github.com/mwiede/jsch/blob/master/src/main/java/com/jcraft/jsch/JplLogger.java), [JulLogger](https://github.com/mwiede/jsch/blob/master/src/main/java/com/jcraft/jsch/JulLogger.java), [Log4j2Logger](https://github.com/mwiede/jsch/blob/master/src/main/java/com/jcraft/jsch/Log4j2Logger.java)& [Slf4jLogger](https://github.com/mwiede/jsch/blob/master/src/main/java/com/jcraft/jsch/Slf4jLogger.java).

Also there is an example, how to implement a fully custom logger in [Logger.java](https://github.com/mwiede/jsch/blob/master/examples/Logger.java)

Any of the above loggers can be enabled with the 
* `JSch.setLogger()`, which sets the global logger
* `JSch.setInstanceLogger()`, which sets the logger of the current Jsch instance, or
* `Session.setLogger()` 

methods.