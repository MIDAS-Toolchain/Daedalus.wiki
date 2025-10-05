# Logging System (`dLogs`) - Usage Guide

## Table of Contents
- [Overview](#overview)
- [Quick Start](#quick-start)
- [Log Levels](#log-levels)
- [Basic Logging](#basic-logging)
- [Advanced Logging](#advanced-logging)
- [Log Handlers](#log-handlers)
- [Filtering](#filtering)
- [Contexts](#contexts)
- [Structured Logging](#structured-logging)
- [Rate Limiting](#rate-limiting)
- [Statistics](#statistics)
- [Complete API Reference](#complete-api-reference)
- [Best Practices](#best-practices)

---

## Overview

The Daedalus logging system (`dLogs`) is a professional-grade, feature-rich logging framework with zero-overhead macros, custom color themes, structured logging, and advanced filtering capabilities.

### When to Use

- Application diagnostics and debugging
- Error tracking and reporting
- Performance monitoring
- Audit trails
- Development workflow
- Production monitoring

---

## Quick Start

### Basic Usage

```c
#include <Daedalus.h>

int main() {
    // Simple logging - uses global logger
    d_LogInfo("Application started");
    d_LogDebug("Initializing subsystems...");

    int result = initialize_engine();
    if (result != 0) {
        d_LogError("Engine initialization failed!");
        return -1;
    }

    d_LogInfo("Application running");

    return 0;
}
```

### Formatted Logging

```c
int player_count = 42;
float fps = 60.5f;

// Printf-style formatting
d_LogInfoF("Server started with %d players", player_count);
d_LogDebugF("Current FPS: %.2f", fps);
d_LogWarningF("Memory usage: %zu MB", memory_used / (1024 * 1024));
```

### Quick Example: Error Handling

```c
FILE* config_file = fopen("config.txt", "r");
if (!config_file) {
    d_LogErrorF("Failed to open config.txt: %s", strerror(errno));
    return -1;
}

d_LogInfo("Configuration loaded successfully");
```

---

## Log Levels

### Level Hierarchy

| Level | Value | Purpose | Color |
|-------|-------|---------|-------|
| `D_LOG_LEVEL_DEBUG` | 0 | Detailed debugging information | Cyan (Blue-Light) |
| `D_LOG_LEVEL_INFO` | 1 | Informational messages | Green (Success) |
| `D_LOG_LEVEL_WARNING` | 2 | Potential issues | Orange (Warning) |
| `D_LOG_LEVEL_ERROR` | 3 | Error conditions | Red (Error) |
| `D_LOG_LEVEL_FATAL` | 4 | Critical failures | Purple (Blinking) |
| `D_LOG_LEVEL_OFF` | 5 | Disable logging | - |

### Setting Log Level

```c
// Set minimum level for global logger
d_SetLogLevel(NULL, D_LOG_LEVEL_WARNING);

// Now only WARNING, ERROR, and FATAL are logged
d_LogDebug("Not shown");      // Suppressed
d_LogInfo("Not shown");       // Suppressed
d_LogWarning("Shown!");       // Logged
d_LogError("Shown!");         // Logged
```

### Getting Log Level

```c
dLogLevel_t current = d_GetLogLevel(NULL);
printf("Current level: %s\n", d_LogLevel_ToString(current));
```

### Level Conversion

```c
// String to level
dLogLevel_t level = d_LogLevel_FromString("ERROR");  // D_LOG_LEVEL_ERROR

// Shortcuts
level = d_LogLevel_FromString("E");   // D_LOG_LEVEL_ERROR
level = d_LogLevel_FromString("W");   // D_LOG_LEVEL_WARNING

// Case insensitive
level = d_LogLevel_FromString("debug");  // D_LOG_LEVEL_DEBUG
level = d_LogLevel_FromString("DEBUG");  // D_LOG_LEVEL_DEBUG

// Level to string
const char* name = d_LogLevel_ToString(D_LOG_LEVEL_INFO);  // "INFO"
```

---

## Basic Logging

### Simple Messages

```c
// Basic level-specific functions
d_LogDebug("This is debug information");
d_LogInfo("This is informational");
d_LogWarning("This is a warning");
d_LogError("This is an error");
d_LogFatal("This is fatal!");
```

### Formatted Messages

```c
// Printf-style formatting
d_LogDebugF("Player %d joined at position (%.2f, %.2f)", id, x, y);
d_LogInfoF("Loading %s... %d%%", filename, progress);
d_LogWarningF("Low memory: %zu MB remaining", free_mem);
d_LogErrorF("Connection failed: code %d", error_code);
d_LogFatalF("Out of memory! Requested: %zu bytes", size);
```

### Extended Logging (with source info)

```c
// Manual source location
d_LogEx(D_LOG_LEVEL_ERROR, __FILE__, __LINE__, __func__, "Custom error");
d_LogExF(D_LOG_LEVEL_INFO, __FILE__, __LINE__, __func__,
         "Value: %d", value);
```

### Using Macros for Zero-Overhead

```c
// Compile-time level checking
#define D_LOG_MIN_LEVEL D_LOG_LEVEL_WARNING

// This is compiled out entirely (zero cost)
D_LOG_DEBUG("This won't exist in binary");

// This is kept
D_LOG_WARNING("This is in the binary");

// With formatting
D_LOG_INFO("Player %d", id);          // May be compiled out
D_LOG_ERROR("Failed: %s", message);   // Always kept
```

---

## Advanced Logging

### Log Builder Pattern

Build complex log messages incrementally:

```c
// Start building a log
dLogBuilder_t* builder = d_LogBegin(D_LOG_LEVEL_INFO);

// Chain append operations
d_LogBuilder_Append(builder, "Processing: ");
d_LogBuilder_Append(builder, filename);
d_LogBuilder_Append(builder, " (");
d_LogBuilder_AppendInt(builder, file_size);
d_LogBuilder_Append(builder, " bytes)");

// Commit (send) the log
d_LogBuilder_End(builder);
```

**Chaining Example:**
```c
d_LogBegin(D_LOG_LEVEL_DEBUG)
    ->Append("Position: (")
    ->AppendFloat(x, 2)
    ->Append(", ")
    ->AppendFloat(y, 2)
    ->Append(")")
    ->End();
```

**Builder Functions:**
- `d_LogBuilder_Append(builder, text)` - Add string
- `d_LogBuilder_AppendInt(builder, value)` - Add integer
- `d_LogBuilder_AppendFloat(builder, value, decimals)` - Add float
- `d_LogBuilder_AppendF(builder, format, ...)` - Add formatted text
- `d_LogBuilder_End(builder)` or `d_LogBuilder_Commit(builder)` - Send log

---

## Log Handlers

### Built-in Handlers

#### Console Handler

```c
// Outputs to stdout with colors
dLogger_t* logger = d_CreateLogger((dLogConfig_t){
    .default_level = D_LOG_LEVEL_DEBUG,
    .include_timestamp = true,
    .include_file_info = true,
    .include_function_name = true,
    .include_thread_id = false
});

d_AddLogHandler(logger, d_ConsoleLogHandler, NULL);
d_SetGlobalLogger(logger);

d_LogInfo("Hello, Console!");
// Output: [2024-01-15 14:23:45] [INFO]  Hello, Console!
```

#### File Handler

```c
FILE* log_file = fopen("app.log", "a");

d_AddLogHandler(logger, d_FileLogHandler, log_file);

d_LogInfo("This goes to both console and file");

// Clean up
fclose(log_file);
```

#### String Handler (Buffer)

```c
dString_t* log_buffer = d_InitString();

d_AddLogHandler(logger, d_StringLogHandler, log_buffer);

d_LogInfo("Captured in buffer");
d_LogError("Also captured");

printf("Log buffer:\n%s", d_PeekString(log_buffer));

d_DestroyString(log_buffer);
```

### Custom Handler

```c
void my_custom_handler(const dLogEntry_t* entry, void* user_data) {
    // Entry fields:
    // - entry->message (dString_t*)
    // - entry->level (dLogLevel_t)
    // - entry->file (const char*)
    // - entry->line (int)
    // - entry->function (const char*)
    // - entry->context (const char*)
    // - entry->thread_id (uint32_t)

    const char* level_str = d_LogLevel_ToString(entry->level);
    const char* msg = d_PeekString(entry->message);

    printf("[CUSTOM] [%s] %s\n", level_str, msg);
}

// Register custom handler
d_AddLogHandler(logger, my_custom_handler, NULL);
```

### Multiple Handlers

```c
FILE* error_log = fopen("errors.log", "a");
FILE* debug_log = fopen("debug.log", "a");

// Console handler (all levels)
d_AddLogHandler(logger, d_ConsoleLogHandler, NULL);

// Error file (only errors)
d_AddLogHandler(logger, d_FileLogHandler, error_log);

// Debug file (all logs)
d_AddLogHandler(logger, d_FileLogHandler, debug_log);
```

### Removing Handlers

```c
// Remove specific handler
d_RemoveLogHandler(logger, d_ConsoleLogHandler);
```

---

## Filtering

### Per-File Level Control

```c
// Create filter builder
dLogFilterBuilder_t* filters = d_CreateFilterBuilder();

// Set levels for specific directories
d_FilterBuilder_AddDirectory(filters, "src/engine", D_LOG_LEVEL_DEBUG);
d_FilterBuilder_AddDirectory(filters, "src/network", D_LOG_LEVEL_WARNING);

// Set levels for file prefixes
d_FilterBuilder_AddPrefix(filters, "test_", D_LOG_LEVEL_DEBUG);

// Set levels for file suffixes
d_FilterBuilder_AddSuffix(filters, "_critical.c", D_LOG_LEVEL_DEBUG);

// Apply to logger
d_FilterBuilder_Apply(logger, filters);

// Clean up
d_DestroyFilterBuilder(filters);
```

### Filter Configuration String

```c
// DSL format: path_pattern=LEVEL
const char* filter_config =
    "src/engine/=DEBUG\n"
    "src/network/=WARNING\n"
    "test_*.c=DEBUG\n"
    "*_critical.c=INFO\n";

d_FilterBuilder_FromString(logger, filter_config);
```

**Filter DSL Syntax:**
- `directory/=LEVEL` - All files in directory
- `prefix*.c=LEVEL` - Files starting with prefix
- `*.suffix=LEVEL` - Files ending with suffix
- `#` - Comment line

---

## Contexts

### Hierarchical Contexts

```c
// Push context
dLogContext_t* ctx = d_PushLogContext("GameEngine");

d_LogInfo("Initializing");
// Output: [GameEngine] Initializing

// Nested context
dLogContext_t* render_ctx = d_PushLogContext("Renderer");

d_LogInfo("Loading shaders");
// Output: [GameEngine::Renderer] Loading shaders

// Pop contexts (LIFO order)
d_PopLogContext(render_ctx);
d_PopLogContext(ctx);
```

### Timed Contexts

```c
dLogContext_t* ctx = d_PushLogContext("LevelLoad");
d_LogContext_EnableTiming(ctx);

// ... do work ...

d_PopLogContext(ctx);
// Automatically logs duration
```

### Context Example

```c
void process_frame() {
    dLogContext_t* frame_ctx = d_PushLogContext("Frame");

    {
        dLogContext_t* physics_ctx = d_PushLogContext("Physics");
        d_LogDebug("Updating physics");
        // [Frame::Physics] Updating physics
        d_PopLogContext(physics_ctx);
    }

    {
        dLogContext_t* render_ctx = d_PushLogContext("Render");
        d_LogDebug("Drawing scene");
        // [Frame::Render] Drawing scene
        d_PopLogContext(render_ctx);
    }

    d_PopLogContext(frame_ctx);
}
```

---

## Structured Logging

### Key-Value Logging

```c
dLogStructured_t* log = d_LogStructured(D_LOG_LEVEL_INFO);

d_LogStructured_Field(log, "event", "user_login");
d_LogStructured_Field(log, "username", "alice");
d_LogStructured_FieldInt(log, "user_id", 12345);
d_LogStructured_FieldFloat(log, "session_duration", 45.5f, 2);
d_LogStructured_FieldBool(log, "success", true);
d_LogStructured_FieldTimestamp(log, "timestamp");

d_LogStructured_Commit(log);
// Output: event=user_login username=alice user_id=12345 session_duration=45.50 success=true timestamp=2024-01-15T14:23:45Z
```

### JSON Mode

```c
dLogStructured_t* log = d_LogStructured(D_LOG_LEVEL_INFO);
d_LogStructured_SetFormat(log, true);  // Enable JSON

d_LogStructured_Field(log, "action", "file_save");
d_LogStructured_Field(log, "filename", "document.txt");
d_LogStructured_FieldInt(log, "size_bytes", 4096);
d_LogStructured_FieldBool(log, "compressed", false);

d_LogStructured_Commit(log);
// Output: {"action":"file_save","filename":"document.txt","size_bytes":4096,"compressed":false}
```

### Cloning Structured Logs

```c
dLogStructured_t* template = d_LogStructured(D_LOG_LEVEL_INFO);
d_LogStructured_Field(template, "app", "MyGame");
d_LogStructured_Field(template, "version", "1.0.0");

// Clone for each event
dLogStructured_t* event1 = d_LogStructured_Clone(template);
d_LogStructured_Field(event1, "event", "start");
d_LogStructured_Commit(event1);

dLogStructured_t* event2 = d_LogStructured_Clone(template);
d_LogStructured_Field(event2, "event", "stop");
d_LogStructured_Commit(event2);

// Don't forget to commit the template if you want to log it
// d_LogStructured_Commit(template);
```

---

## Rate Limiting

### Basic Rate Limiting

```c
// Log at most 5 times per second
for (int i = 0; i < 1000; i++) {
    d_LogRateLimited(D_LOG_LEVEL_WARNING, 5, 1.0, "Spam warning!");
    // Only first 5 within 1 second are logged
}
```

### Formatted Rate-Limited Logs

```c
// Hash the format string (not the final message)
for (int i = 0; i < 100; i++) {
    d_LogRateLimitedF(
        D_LOG_RATE_LIMIT_FLAG_HASH_FORMAT_STRING,
        D_LOG_LEVEL_ERROR,
        10,     // Max 10 per window
        60.0,   // 60 second window
        "Error processing request %d",
        i
    );
}
// Logs first 10 errors in 60 seconds, then suppresses rest
```

**Rate Limit Flags:**
- `D_LOG_RATE_LIMIT_FLAG_HASH_MESSAGE` - Hash final rendered message (default)
- `D_LOG_RATE_LIMIT_FLAG_HASH_FORMAT_STRING` - Hash format string only

**Parameters:**
- `max_count`: Maximum logs per time window
- `time_window`: Time window in seconds
- Counter resets after window expires

---

## Statistics

### Getting Log Statistics

```c
dLogStats_t stats;
d_GetLogStats(logger, &stats);

printf("=== Log Statistics ===\n");
printf("Total logs: %llu\n", stats.total_logs);
printf("By level:\n");
printf("  DEBUG:   %llu\n", stats.logs_by_level[D_LOG_LEVEL_DEBUG]);
printf("  INFO:    %llu\n", stats.logs_by_level[D_LOG_LEVEL_INFO]);
printf("  WARNING: %llu\n", stats.logs_by_level[D_LOG_LEVEL_WARNING]);
printf("  ERROR:   %llu\n", stats.logs_by_level[D_LOG_LEVEL_ERROR]);
printf("  FATAL:   %llu\n", stats.logs_by_level[D_LOG_LEVEL_FATAL]);
printf("Suppressed: %llu\n", stats.suppressed_logs);
printf("Rate limited: %llu\n", stats.rate_limited_logs);
printf("Total time: %.3f ms\n", stats.total_log_time * 1000.0);
printf("Handler errors: %u\n", stats.handler_errors);
```

### Resetting Statistics

```c
d_ResetLogStats(logger);
```

---

## Complete API Reference

### Core Logging Functions

| Function | Purpose |
|----------|---------|
| `d_Log(level, message)` | Simple log message |
| `d_LogF(level, format, ...)` | Formatted log message |
| `d_LogEx(level, file, line, func, message)` | Log with source info |
| `d_LogExF(level, file, line, func, format, ...)` | Formatted with source info |

### Convenience Functions

| Function | Purpose |
|----------|---------|
| `d_LogDebug(message)` | Log at DEBUG level |
| `d_LogInfo(message)` | Log at INFO level |
| `d_LogWarning(message)` | Log at WARNING level |
| `d_LogError(message)` | Log at ERROR level |
| `d_LogFatal(message)` | Log at FATAL level |
| `d_LogDebugF(format, ...)` | Formatted DEBUG |
| `d_LogInfoF(format, ...)` | Formatted INFO |
| `d_LogWarningF(format, ...)` | Formatted WARNING |
| `d_LogErrorF(format, ...)` | Formatted ERROR |
| `d_LogFatalF(format, ...)` | Formatted FATAL |

### Logger Management

| Function | Purpose |
|----------|---------|
| `d_CreateLogger(config)` | Create new logger |
| `d_DestroyLogger(logger)` | Free logger |
| `d_SetGlobalLogger(logger)` | Set global logger |
| `d_GetGlobalLogger()` | Get global logger |
| `d_SetLogLevel(logger, level)` | Set minimum level |
| `d_GetLogLevel(logger)` | Get current level |

### Handlers

| Function | Purpose |
|----------|---------|
| `d_AddLogHandler(logger, handler, data)` | Register handler |
| `d_RemoveLogHandler(logger, handler)` | Unregister handler |
| `d_ConsoleLogHandler(entry, data)` | Built-in console output |
| `d_FileLogHandler(entry, data)` | Built-in file output |
| `d_StringLogHandler(entry, data)` | Built-in string buffer |

### Filtering

| Function | Purpose |
|----------|---------|
| `d_CreateFilterBuilder()` | Create filter builder |
| `d_FilterBuilder_AddDirectory(builder, path, level)` | Filter by directory |
| `d_FilterBuilder_AddPrefix(builder, prefix, level)` | Filter by prefix |
| `d_FilterBuilder_AddSuffix(builder, suffix, level)` | Filter by suffix |
| `d_FilterBuilder_Apply(logger, builder)` | Apply filters |
| `d_FilterBuilder_FromString(logger, config)` | Load from DSL string |
| `d_DestroyFilterBuilder(builder)` | Free builder |

### Log Builder

| Function | Purpose |
|----------|---------|
| `d_LogBegin(level)` | Start building log |
| `d_LogBuilder_Append(builder, text)` | Append string |
| `d_LogBuilder_AppendInt(builder, value)` | Append integer |
| `d_LogBuilder_AppendFloat(builder, value, decimals)` | Append float |
| `d_LogBuilder_AppendF(builder, format, ...)` | Append formatted |
| `d_LogBuilder_End(builder)` | Commit log |
| `d_LogBuilder_Commit(builder)` | Alias for End |

### Structured Logging

| Function | Purpose |
|----------|---------|
| `d_LogStructured(level)` | Create structured log |
| `d_LogStructured_Field(builder, key, value)` | Add string field |
| `d_LogStructured_FieldInt(builder, key, value)` | Add int field |
| `d_LogStructured_FieldFloat(builder, key, value, decimals)` | Add float field |
| `d_LogStructured_FieldBool(builder, key, value)` | Add bool field |
| `d_LogStructured_FieldTimestamp(builder, key)` | Add timestamp |
| `d_LogStructured_SetFormat(builder, json)` | Set output format |
| `d_LogStructured_Clone(source)` | Clone structured log |
| `d_LogStructured_Commit(builder)` | Send log |

### Contexts

| Function | Purpose |
|----------|---------|
| `d_PushLogContext(name)` | Enter context |
| `d_PopLogContext(context)` | Exit context |
| `d_LogContext_EnableTiming(context)` | Enable timing |

### Conditional & Rate-Limited

| Function | Purpose |
|----------|---------|
| `d_LogIf(condition, level, message)` | Log if true |
| `d_LogIfF(condition, level, format, ...)` | Formatted conditional |
| `d_LogRateLimited(level, max, window, message)` | Rate-limited log |
| `d_LogRateLimitedF(flag, level, max, window, format, ...)` | Formatted rate-limited |

### Utilities

| Function | Purpose |
|----------|---------|
| `d_LogLevel_ToString(level)` | Level to string |
| `d_LogLevel_FromString(str)` | Parse level |
| `d_LogLevel_GetColor(level)` | Get ANSI color |
| `d_GetLogStats(logger, stats)` | Get statistics |
| `d_ResetLogStats(logger)` | Reset statistics |

---

## Best Practices

### ✅ Use Appropriate Levels

```c
// GOOD: Correct level usage
d_LogDebug("Variable x = %d", x);               // Development info
d_LogInfo("Server started on port %d", port);  // Important events
d_LogWarning("Low memory: %zu bytes", free);   // Potential issues
d_LogError("Failed to open file: %s", path);   // Recoverable errors
d_LogFatal("Out of memory!");                  // Critical failures

// AVOID: Wrong levels
d_LogError("Server started");     // Not an error!
d_LogDebug("Critical failure");   // Too low for critical!
```

### ✅ Use Zero-Overhead Macros

```c
// GOOD: Compile-time optimization
#define D_LOG_MIN_LEVEL D_LOG_LEVEL_INFO

// This is compiled out (zero cost in release builds)
D_LOG_DEBUG("Expensive debug info: %s", calculate_debug_info());

// This remains
D_LOG_INFO("Important message");

// AVOID: Runtime checks only
d_LogDebug("Debug info");  // Always has function call overhead
```

### ✅ Format Strings Wisely

```c
// GOOD: Efficient formatting
d_LogInfoF("Player %d joined", player_id);

// AVOID: Wasteful string building
char buffer[256];
snprintf(buffer, sizeof(buffer), "Player %d joined", player_id);
d_LogInfo(buffer);

// BEST: Use log builder for complex messages
d_LogBegin(D_LOG_LEVEL_INFO)
    ->Append("Player ")
    ->AppendInt(player_id)
    ->Append(" joined")
    ->End();
```

### ✅ Use Contexts for Grouping

```c
// GOOD: Structured contexts
void update_physics() {
    dLogContext_t* ctx = d_PushLogContext("Physics");

    d_LogDebug("Updating collisions");
    d_LogDebug("Updating forces");

    d_PopLogContext(ctx);
}
// All logs prefixed with [Physics]

// AVOID: Manual prefixes
d_LogDebug("[Physics] Updating collisions");
d_LogDebug("[Physics] Updating forces");
```

### ✅ Rate Limit Repeated Messages

```c
// GOOD: Prevent spam
while (network_poll()) {
    if (packet_dropped) {
        d_LogRateLimitedF(
            D_LOG_RATE_LIMIT_FLAG_HASH_FORMAT_STRING,
            D_LOG_LEVEL_WARNING,
            10, 1.0,  // Max 10 per second
            "Packet dropped: seq=%u",
            sequence
        );
    }
}

// AVOID: Unlimited logging
while (network_poll()) {
    if (packet_dropped) {
        d_LogWarningF("Packet dropped: seq=%u", sequence);
        // Floods logs!
    }
}
```

### ✅ Structured Logs for Metrics

```c
// GOOD: Machine-parseable
dLogStructured_t* log = d_LogStructured(D_LOG_LEVEL_INFO);
d_LogStructured_SetFormat(log, true);  // JSON
d_LogStructured_Field(log, "event", "frame");
d_LogStructured_FieldInt(log, "frame_num", frame_count);
d_LogStructured_FieldFloat(log, "fps", current_fps, 2);
d_LogStructured_FieldFloat(log, "ms", frame_time_ms, 3);
d_LogStructured_Commit(log);
// Easy to parse and analyze

// AVOID: Unstructured metrics
d_LogInfoF("Frame %d: %.2f FPS, %.3f ms", frame_count, current_fps, frame_time_ms);
// Hard to parse programmatically
```

### ✅ Clean Up Resources

```c
// GOOD: Proper cleanup
dLogger_t* logger = d_CreateLogger(config);
FILE* log_file = fopen("app.log", "a");
d_AddLogHandler(logger, d_FileLogHandler, log_file);

// ... use logger ...

fclose(log_file);          // Close file first
d_DestroyLogger(logger);   // Then destroy logger

// AVOID: Resource leak
dLogger_t* logger = d_CreateLogger(config);
FILE* log_file = fopen("app.log", "a");
d_AddLogHandler(logger, d_FileLogHandler, log_file);
// Forgot to close file and destroy logger!
```

### ✅ Use Filters for Large Codebases

```c
// GOOD: Fine-grained control
dLogFilterBuilder_t* filters = d_CreateFilterBuilder();
d_FilterBuilder_AddDirectory(filters, "src/engine", D_LOG_LEVEL_DEBUG);
d_FilterBuilder_AddDirectory(filters, "src/ui", D_LOG_LEVEL_INFO);
d_FilterBuilder_AddDirectory(filters, "src/network", D_LOG_LEVEL_WARNING);
d_FilterBuilder_Apply(logger, filters);
d_DestroyFilterBuilder(filters);

// AVOID: One-size-fits-all
d_SetLogLevel(logger, D_LOG_LEVEL_INFO);  // Too coarse
```

### ⚠️ Common Pitfalls

**DON'T forget to commit builders:**
```c
// WRONG ❌ - Nothing logged!
d_LogBegin(D_LOG_LEVEL_INFO)
    ->Append("Message");
// Forgot to call ->End()!

// RIGHT ✅
d_LogBegin(D_LOG_LEVEL_INFO)
    ->Append("Message")
    ->End();
```

**DON'T use expensive operations in debug logs:**
```c
// WRONG ❌ - Still evaluated even if suppressed
d_LogDebug(expensive_debug_string());

// RIGHT ✅ - Use macro for zero cost
D_LOG_DEBUG_F("Debug: %s", expensive_debug_string());
// Or check level first
if (d_GetLogLevel(NULL) <= D_LOG_LEVEL_DEBUG) {
    d_LogDebug(expensive_debug_string());
}
```

**DON'T forget LIFO context order:**
```c
// WRONG ❌ - Not LIFO!
dLogContext_t* ctx1 = d_PushLogContext("A");
dLogContext_t* ctx2 = d_PushLogContext("B");
d_PopLogContext(ctx1);  // Should pop ctx2 first!
d_PopLogContext(ctx2);

// RIGHT ✅ - LIFO order
dLogContext_t* ctx1 = d_PushLogContext("A");
dLogContext_t* ctx2 = d_PushLogContext("B");
d_PopLogContext(ctx2);  // Pop in reverse order
d_PopLogContext(ctx1);
```

---

## Quick Reference Card

| Task | Code |
|------|------|
| **Simple log** | `d_LogInfo("Message")` |
| **Formatted log** | `d_LogInfoF("Value: %d", x)` |
| **Set level** | `d_SetLogLevel(NULL, D_LOG_LEVEL_WARNING)` |
| **Create logger** | `d_CreateLogger(config)` |
| **Add handler** | `d_AddLogHandler(logger, handler, data)` |
| **Push context** | `d_PushLogContext("Name")` |
| **Pop context** | `d_PopLogContext(ctx)` |
| **Build log** | `d_LogBegin(level)->Append("...")->End()` |
| **Structured** | `d_LogStructured(level)->Field(k, v)->Commit()` |
| **Rate limit** | `d_LogRateLimited(level, max, window, msg)` |
| **Conditional** | `d_LogIf(cond, level, msg)` |
| **Get stats** | `d_GetLogStats(logger, &stats)` |

---

**🏗️ Part of the Daedalus Library**
*Master-crafted tools for the MIDAS Toolchain*

For more documentation, see:
- [Dynamic Strings](Usage-Strings.md)
- [Dynamic Arrays](Usage-Arrays.md)
- [Dynamic Hash Tables](Usage-Tables.md)
- [Static Arrays](Usage-Static-Arrays.md)
