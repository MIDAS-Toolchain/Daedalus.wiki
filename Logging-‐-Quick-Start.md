# Logging - Quick Start

Leveled logging with colored output, custom handlers, context stacking, and rate limiting.

## Basic Usage

No setup needed — just call the log functions:

```c
#include <Daedalus.h>

int main(void)
{
    d_LogInfo("Game started");
    d_LogInfoF("Player %s joined", "Alice");
    d_LogWarning("Low memory");
    d_LogErrorF("Failed to load %s", "level3.dat");

    return 0;
}
```

These use the global logger and print to the console with colored output.

## Log Levels

Five levels, from least to most severe:

| Level | Function | Formatted |
|-------|----------|-----------|
| Debug | `d_LogDebug(msg)` | `d_LogDebugF(fmt, ...)` |
| Info | `d_LogInfo(msg)` | `d_LogInfoF(fmt, ...)` |
| Warning | `d_LogWarning(msg)` | `d_LogWarningF(fmt, ...)` |
| Error | `d_LogError(msg)` | `d_LogErrorF(fmt, ...)` |
| Fatal | `d_LogFatal(msg)` | `d_LogFatalF(fmt, ...)` |

Set the minimum level to filter noise:

```c
d_SetLogLevel(NULL, D_LOG_LEVEL_WARNING);  // NULL = global logger
// Now only warnings, errors, and fatals show up
```

## Custom Logger

```c
// Configure
dLogConfig_t config = {
    .min_level = D_LOG_LEVEL_DEBUG,
    .enable_colors = true,
    .enable_timestamps = true,
    .enable_source_location = false
};

dLogger_t* logger = d_CreateLogger(config);
d_SetGlobalLogger(logger);

// Now all d_Log* calls use your logger
d_LogInfo("Using custom logger");

// Cleanup
d_DestroyLogger(logger);
```

## Log Handlers

Send logs somewhere besides the console:

```c
// Log to a file
FILE* log_file = fopen("game.log", "w");
d_AddLogHandler(NULL, d_FileLogHandler, log_file);

// Log to a string builder
dString_t* log_buffer = d_StringInit();
d_AddLogHandler(NULL, d_StringLogHandler, log_buffer);

// Write your own handler
void my_handler(const dLogEntry_t* entry, void* user_data)
{
    printf("[%s] %s\n",
           d_LogLevel_ToString(entry->level),
           d_StringPeek(entry->message));
}

d_AddLogHandler(NULL, my_handler, NULL);
```

## Log Contexts

Group related log messages:

```c
dLogContext_t* ctx = d_PushLogContext("loading");
d_LogInfo("Loading assets...");
d_LogInfo("Loading sounds...");
d_PopLogContext(ctx);
```

Add timing to see how long a section takes:

```c
dLogContext_t* ctx = d_PushLogContext("render");
d_LogContext_EnableTiming(ctx);

// ... rendering code ...

d_PopLogContext(ctx);  // logs elapsed time
```

## Throttled Logging

Rate-limit logs that would spam every frame:

```c
// Only logs once per second, even if called 60 times/sec
d_LogInfoF_Throttle(1.0, "FPS: %d", current_fps);
d_LogWarningF_Throttle(5.0, "Memory usage: %d MB", mem_mb);
```

The interval is in seconds. Each call site tracks its own timer independently.

## Enable/Disable

```c
d_SetLoggingEnabled(false);  // silence everything
d_SetLoggingEnabled(true);   // turn it back on

if (d_IsLoggingEnabled()) {
    // ...
}
```

## API Quick Reference

| Function | What it does |
|----------|-------------|
| `d_LogInfo(msg)` / `d_LogInfoF(fmt, ...)` | Log at info level |
| `d_LogDebug`, `d_LogWarning`, `d_LogError`, `d_LogFatal` | Other levels (+ F variants) |
| `d_CreateLogger(config)` | Create custom logger |
| `d_DestroyLogger(logger)` | Free logger |
| `d_SetGlobalLogger(logger)` | Set as default |
| `d_GetGlobalLogger()` | Get current default |
| `d_SetLogLevel(logger, level)` | Set minimum level (NULL = global) |
| `d_SetLoggingEnabled(bool)` | Global on/off |
| `d_AddLogHandler(logger, handler, data)` | Register output handler |
| `d_RemoveLogHandler(logger, handler)` | Unregister handler |
| `d_PushLogContext(name)` | Start named context |
| `d_PopLogContext(ctx)` | End context |
| `d_LogContext_EnableTiming(ctx)` | Time the context block |
| `d_LogLevel_ToString(level)` | Level to string ("DEBUG", etc.) |
| `d_LogInfoF_Throttle(interval, fmt, ...)` | Rate-limited logging |

Built-in handlers: `d_ConsoleLogHandler`, `d_FileLogHandler`, `d_StringLogHandler`.

---

**Remember:** Logging works out of the box with zero setup. You only need `d_CreateLogger` if you want custom behavior.
