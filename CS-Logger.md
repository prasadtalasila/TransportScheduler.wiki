Opinionated choices on https://hexdocs.pm/logger/Logger.html with configurable backends.

The preferred backends are Files (https://github.com/onkel-dirtus/logger_file_backend)

Some existing documentation of latest Elixir releases, say that the in-built Logger supports file backends. If it does that, then we should not use `logger_file_backend` module.

## Logger
[`Logger`](https://hexdocs.pm/logger/Logger.html) module provides logging for Elixir applications. Logging is useful for tracking when an event of interest happens in your system.
### Levels
* `:debug` - for debug related messages
* `:info` - for information of any kind
* `:warn` - for warnings
* `:error` - for errors

Some of the commonly used functions given in the `Logger` module are as follows-
* `add_backend(backend, opts \\ [])` - Adds a new backend
```elixir
Logger.add_backend(:error_backend, [level: :error])
```
* `configure(options)` - Configures the logger.
```elixir
# Changes the log level to :error
Logger.configure([level: :error])
```
* `configure_backend(backend, options)` - Configures the given backend. However, the backend needs to be started and running in order to be configured at runtime.
```elixir
Logger.configure_backend(:error_backend, [level: :error])
```
* `debug(chardata_or_fun, metadata \\ [])` - Logs a debug message and returns `:ok` or `{:error, reason}` tuple.
```elixir
Logger.debug("This is a debug message")
Logger.debug(fn -> "Expensive to calculate debug" end)
Logger.debug(fn -> {"expensive to calculate debug", [additional: :metadata]} end)
```
* `disable(pid)` - Disables logging for the current process. Currently the only accepted PID is `self()`.
```elixir
Logger.disable(self())
```
* `enable(pid)` - Enables logging for the current process. Currently the only accepted PID is `self()`.
```elixir
Logger.enable(self())
```
* `error(chardata_or_fun, metadata \\ [])` - Logs an error message and returns `:ok` or `{:error, reason}` tuple.
```elixir
Logger.error("This is an error message")
Logger.error(fn -> "expensive to calculate error" end)
Logger.error(fn -> {"expensive to calculate error", [additional: :metadata]} end)
```
* `flush()` - Flushes the logger. This ensures all the messages sent to `Logger` prior to this call will be processed. This is useful for testing and it should not be called in production code.
```elixir
Logger.flush()
```
* `info(chardata_or_fun, metadata \\ [])` - Logs an info message and returns `:ok` or `{:error, reason}` tuple.
```elixir
Logger.info("This is an info message")
Logger.info(fn -> "expensive to calculate info" end)
Logger.info(fn -> {"expensive to calculate info", [additional: :metadata]} end)
```
* `level()`- Retrieves the `Logger` level.
```elixir
Logger.level()
```
* `metadata()` - Reads the current process metadata.
```elixir
Logger.metadata()
```
* `metadata(keyword)` - Alters the current process metadata according to the given keyword list. This function will merge the given keyword list into the existing metadata.
```elixir
Logger.metadata([a: "value1", b: "value2", c: "value3"])
Logger.metadata() # [c: "value3", b: "value2", a: "value1"]
```
* `warn()` - Logs a warn message and returns `:ok` or `{:error, reason}` tuple.
```elixir
Logger.warn("This is a warn message")
Logger.warn(fn -> "expensive to calculate warn" end)
Logger.warn(fn -> {"expensive to calculate warn", [additional: :metadata]} end)
```
### Configurations
`Logger` supports a wide range of configurations. The configuration must be set via config files (such as config/config.exs) before the `:logger` application is started. However, it can also be changed dynamically during runtime via `Logger.configure/1`.

To be able to log the messages to a file(say error.log), we will need to configure different backends as shown below.
```elixir
# tell logger to load a LoggerFileBackend processes
config :logger, 
    backends: [{LoggerFileBackend, :info},
	{LoggerFileBackend, :warn},
	{LoggerFileBackend, :error},
	{LoggerFileBackend, :debug}]
```
With this configuration, the `:logger` will start `LoggerFileBackend` named `{LoggerFileBackend, :info}`, `{LoggerFileBackend, :warn}`,
`{LoggerFileBackend, :error}` and
`{LoggerFileBackend, :debug}`. Now we need to set the correct file path and log levels for the backend - 
```elixir
# configuration for the {LoggerFileBackend, :info} backend
config :logger, :info,
	level: :info,
	path: "path-to-file/info.log",
	format: "[$time] $message\n"

# configuration for the {LoggerFileBackend, :debug} backend
config :logger, :debug,
	level: :debug,
	path: "path-to-file/debug.log",
	format: "[$time] $message\n"

# configuration for the {LoggerFileBackend, :error} backend
config :logger, :error,
	level: :error,
	path: "path-to-file/error.log",
	format: "[$time] $message\n"

# configuration for the {LoggerFileBackend, :warn} backend
config :logger, :warn,
	level: :warn,
	path: "path-to-file/warn.log",
	format: "[$time] $message\n"
```
More information can be found out at [Logger](https://hexdocs.pm/logger/Logger.html#metadata/1) module documentation and [LoggerFileBackend](https://github.com/onkel-dirtus/logger_file_backend).
