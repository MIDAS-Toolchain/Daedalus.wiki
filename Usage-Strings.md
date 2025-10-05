# Dynamic Strings (`dString_t`) - Usage Guide

## Table of Contents
- [Overview](#overview)
- [Quick Start](#quick-start)
- [Core Operations](#core-operations)
- [Building Strings](#building-strings)
- [Python-Style Operations](#python-style-operations)
- [Text Formatting](#text-formatting)
- [String Comparison](#string-comparison)
- [Advanced Features](#advanced-features)
- [Complete API Reference](#complete-api-reference)
- [Best Practices](#best-practices)

---

## Overview

**`dString_t`** is a high-performance dynamic string builder for C that eliminates the pain of manual memory management while providing Python-like convenience functions.

### Why Use `dString_t`?

- ✅ **Automatic memory management** - grows as needed with doubling strategy
- ✅ **Safe string operations** - prevents buffer overflows and dangling pointers
- ✅ **Python-inspired API** - slice, join, split operations you already know
- ✅ **Rich formatting** - printf-style, templates, progress bars, padding
- ✅ **Self-append safe** - handles edge cases like `d_AppendToString(str, str->str, len)`
- ✅ **Binary-safe** - supports embedded null bytes via length tracking

### Structure Definition

```c
typedef struct {
    char* str;          // Dynamically allocated character buffer
    size_t alloced;     // Total bytes allocated (including null terminator)
    size_t len;         // Current string length (excluding null terminator)
} dString_t;
```

> ⚠️ **Warning:** Never modify `str`, `alloced`, or `len` directly. Always use the provided API functions.

---

## Quick Start

### Basic Lifecycle

```c
#include <Daedalus.h>

// 1. Create a new string
dString_t* str = d_InitString();

// 2. Build content
d_AppendToString(str, "Hello, ", 0);
d_AppendToString(str, "World!", 0);

// 3. Use the string
printf("%s\n", d_PeekString(str));  // Output: Hello, World!

// 4. Clean up
d_DestroyString(str);
```

### Quick Example: Building a Path

```c
dString_t* path = d_InitString();
const char* parts[] = {"usr", "local", "bin"};
d_AppendCharToString(path, '/');
d_JoinStrings(path, parts, 3, "/");
printf("%s\n", d_PeekString(path));  // Output: /usr/local/bin
d_DestroyString(path);
```

---

## Core Operations

### Creating and Destroying Strings

| Function | Description | Returns |
|----------|-------------|---------|
| `d_InitString()` | Create a new empty string | `dString_t*` or `NULL` on failure |
| `d_DestroyString(sb)` | Free all memory | `void` |
| `d_CloneString(source)` | Deep copy of a string | `dString_t*` or `NULL` |

```c
// Create
dString_t* str = d_InitString();
if (str == NULL) {
    fprintf(stderr, "Failed to allocate string\n");
    return -1;
}

// Clone
dString_t* copy = d_CloneString(str);

// Clean up
d_DestroyString(copy);
d_DestroyString(str);
```

### Setting and Getting Content

```c
dString_t* str = d_InitString();

// Set content (replaces existing)
d_SetString(str, "New content", 0);

// Get read-only pointer (do not free!)
const char* text = d_PeekString(str);
printf("%s\n", text);

// Get length
size_t len = d_GetLengthOfString(str);
printf("Length: %zu\n", len);

// Create independent copy (caller must free)
size_t copy_len;
char* owned_copy = d_DumpString(str, &copy_len);
printf("Copy: %s (len=%zu)\n", owned_copy, copy_len);
free(owned_copy);  // You own this memory!

d_DestroyString(str);
```

### Clearing and Truncating

```c
dString_t* str = d_InitString();
d_AppendToString(str, "Hello, World!", 0);

// Clear everything (memory is retained for reuse)
d_ClearString(str);
printf("After clear: '%s'\n", d_PeekString(str));  // Output: ''

// Rebuild
d_AppendToString(str, "Hello, World!", 0);

// Truncate to 5 characters
d_TruncateString(str, 5);
printf("After truncate: '%s'\n", d_PeekString(str));  // Output: 'Hello'

// Drop first 2 characters
d_DropString(str, 2);
printf("After drop: '%s'\n", d_PeekString(str));  // Output: 'llo'

d_DestroyString(str);
```

---

## Building Strings

### Appending Text

```c
dString_t* str = d_InitString();

// Append C string (auto-detect length with 0)
d_AppendToString(str, "Hello", 0);

// Append with explicit length
d_AppendToString(str, " World!", 7);

// Append at most N characters
d_AppendToStringN(str, " Extra text here", 6);  // Appends " Extra"

// Append single character
d_AppendCharToString(str, '!');

printf("%s\n", d_PeekString(str));  // Output: Hello World! Extra!
d_DestroyString(str);
```

### Appending Numbers

```c
dString_t* str = d_InitString();

// Append integer
d_AppendToString(str, "Count: ", 0);
d_AppendIntToString(str, 42);

// Append float with precision
d_AppendToString(str, ", Pi: ", 0);
d_AppendFloatToString(str, 3.14159, 2);  // 2 decimal places

printf("%s\n", d_PeekString(str));  // Output: Count: 42, Pi: 3.14
d_DestroyString(str);
```

### Printf-Style Formatting

```c
dString_t* str = d_InitString();

d_FormatString(str, "Player: %s\n", "Alice");
d_FormatString(str, "Score: %d\n", 9001);
d_FormatString(str, "Health: %.1f%%\n", 87.5);

printf("%s", d_PeekString(str));
// Output:
// Player: Alice
// Score: 9001
// Health: 87.5%

d_DestroyString(str);
```

### Template Substitution

```c
dString_t* str = d_InitString();

const char* template = "Hello {name}, you have {count} messages!";
const char* keys[] = {"name", "count"};
const char* values[] = {"Bob", "3"};

d_ApplyTemplateToString(str, template, keys, values, 2);
printf("%s\n", d_PeekString(str));
// Output: Hello Bob, you have 3 messages!

d_DestroyString(str);
```

**Template Features:**
- Placeholders: `{keyname}` (case-sensitive, no spaces)
- Unmatched placeholders are left as-is
- Nested braces treated as literals
- Keys longer than 255 chars treated as literals

---

## Python-Style Operations

### String Slicing

Python-like slicing with negative indices support:

```c
dString_t* result = d_InitString();
const char* text = "Hello, World!";

// Basic slice [1:5]
d_SliceString(result, text, 1, 5);
printf("%s\n", d_PeekString(result));  // Output: ello

d_ClearString(result);

// Negative indices: [-6:-1] means last 6 chars to end
d_SliceString(result, text, -6, -1);
printf("%s\n", d_PeekString(result));  // Output: World!

d_ClearString(result);

// Get everything: [0:-1]
d_SliceString(result, text, 0, -1);
printf("%s\n", d_PeekString(result));  // Output: Hello, World!

d_DestroyString(result);
```

**Slice Behavior:**
- `start`: inclusive (negative counts from end)
- `end`: exclusive (negative counts from end, **-1 = end of string**)
- Indices clamped to valid range
- Invalid ranges produce empty result

### Joining Arrays

```c
dString_t* path = d_InitString();

const char* parts[] = {"home", "user", "documents", "file.txt"};
d_JoinStrings(path, parts, 4, "/");

printf("%s\n", d_PeekString(path));  // Output: home/user/documents/file.txt
d_DestroyString(path);
```

```c
dString_t* csv = d_InitString();

const char* fields[] = {"Alice", "42", "Engineer"};
d_JoinStrings(csv, fields, 3, ", ");

printf("%s\n", d_PeekString(csv));  // Output: Alice, 42, Engineer
d_DestroyString(csv);
```

**Join Features:**
- NULL strings treated as empty
- NULL separator = no separation
- Use for paths, CSV, comma-lists, etc.

### Splitting Strings

Split strings into dynamic arrays of `dString_t*`:

```c
// Split CSV
dArray_t* parts = d_SplitString("apple,banana,cherry", ",");

for (size_t i = 0; i < parts->count; i++) {
    dString_t** str_ptr = (dString_t**)d_IndexDataFromArray(parts, i);
    printf("Part %zu: %s\n", i, d_PeekString(*str_ptr));
}
// Output:
// Part 0: apple
// Part 1: banana
// Part 2: cherry

// IMPORTANT: Free the split result!
d_FreeSplitStringArray(parts);
```

```c
// Split by multi-char delimiter
dArray_t* sentences = d_SplitString("Hello::World::Test", "::");

for (size_t i = 0; i < sentences->count; i++) {
    dString_t** str = (dString_t**)d_IndexDataFromArray(sentences, i);
    printf("%s\n", d_PeekString(*str));
}
// Output:
// Hello
// World
// Test

d_FreeSplitStringArray(sentences);
```

**Split Features:**
- Returns `dArray_t*` of `dString_t*` pointers
- Empty strings between delimiters are included
- Must free with `d_FreeSplitStringArray()` to prevent leaks
- Multi-character delimiters supported
- No delimiter found = array with single element

---

## Text Formatting

### Padding

```c
dString_t* str = d_InitString();

// Left padding (right-aligned)
d_PadLeftString(str, "42", 5, '0');
printf("'%s'\n", d_PeekString(str));  // Output: '00042'

d_ClearString(str);

// Right padding (left-aligned)
d_PadRightString(str, "Name", 10, '.');
printf("'%s'\n", d_PeekString(str));  // Output: 'Name......'

d_ClearString(str);

// Center padding
d_PadCenterString(str, "TITLE", 15, '=');
printf("'%s'\n", d_PeekString(str));  // Output: '=====TITLE====='

d_DestroyString(str);
```

**Padding Behavior:**
- If text ≥ width, no padding added
- Center padding: left side gets less if uneven
- Common uses: tables, menus, headers

### Progress Bars

```c
dString_t* bar = d_InitString();

// Progress: 70 out of 100
d_AppendToString(bar, "Progress: ", 0);
d_AppendProgressBarToString(bar, 70, 100, 20, '█', '░');
d_FormatString(bar, " %d%%", 70);

printf("%s\n", d_PeekString(bar));
// Output: Progress: [██████████████░░░░░░] 70%

d_DestroyString(bar);
```

**Progress Bar Parameters:**
- `current`: current value
- `max`: maximum value
- `width`: bar width (excluding brackets)
- `fill_char`: character for filled portion
- `empty_char`: character for empty portion

**Bar Format:** `[████████----]` (width + 2 for brackets)

### Repeating Characters

```c
dString_t* str = d_InitString();

d_RepeatString(str, '=', 40);
printf("%s\n", d_PeekString(str));
// Output: ========================================

d_ClearString(str);

// Build a separator line
d_RepeatString(str, '-', 20);
printf("%s\n", d_PeekString(str));
// Output: --------------------

d_DestroyString(str);
```

---

## String Comparison

### Comparing dString_t Objects

```c
dString_t* str1 = d_InitString();
dString_t* str2 = d_InitString();

d_SetString(str1, "apple", 0);
d_SetString(str2, "banana", 0);

int cmp = d_CompareStrings(str1, str2);
if (cmp < 0) {
    printf("str1 < str2\n");  // This will print
} else if (cmp > 0) {
    printf("str1 > str2\n");
} else {
    printf("str1 == str2\n");
}

d_DestroyString(str1);
d_DestroyString(str2);
```

**Comparison Rules:**
- Returns: `< 0` if str1 < str2, `0` if equal, `> 0` if str1 > str2
- Lexicographical ordering (like `strcmp`)
- Both invalid → equal (0)
- Invalid string < valid string
- **Binary-safe:** uses `memcmp` with length awareness

### Comparing with C-Strings

More efficient than creating temporary `dString_t`:

```c
dString_t* str = d_InitString();
d_SetString(str, "hello", 0);

// Compare with C-string directly
if (d_CompareStringToCString(str, "hello") == 0) {
    printf("Strings are equal!\n");
}

if (d_CompareStringToCString(str, "world") < 0) {
    printf("'hello' comes before 'world'\n");
}

d_DestroyString(str);
```

**C-String Comparison Rules:**
- Same ordering semantics as `d_CompareStrings()`
- NULL/empty C-string == invalid dString_t
- Performance optimized (no allocations)
- Critical for interfacing with external APIs

---

## Advanced Features

### Loading Strings from Files

```c
// Load entire file into C-string (caller must free)
char* file_contents = d_CreateStringFromFile("config.txt");
if (file_contents != NULL) {
    printf("File contents:\n%s\n", file_contents);
    free(file_contents);  // You own this memory!
} else {
    fprintf(stderr, "Failed to load file\n");
}
```

**Features:**
- Returns `char*` (not `dString_t*`)
- Null-terminated
- Returns `NULL` on error (file not found, allocation failure)
- Caller must `free()` the result

**Use Case:**
```c
// Load shader source
char* vertex_shader = d_CreateStringFromFile("shader.vert");
if (vertex_shader) {
    glShaderSource(shader_id, 1, &vertex_shader, NULL);
    free(vertex_shader);
}
```

### Self-Append Safety

The library handles tricky self-reference cases:

```c
dString_t* str = d_InitString();
d_SetString(str, "Hello", 0);

// Append string to itself (dangerous without safety!)
d_AppendToString(str, str->str, 0);

printf("%s\n", d_PeekString(str));  // Output: HelloHello (safe!)
d_DestroyString(str);
```

**How it works:**
1. Detects when `str` points inside own buffer
2. Saves offset (not pointer) before realloc
3. Recalculates pointer after potential buffer move
4. Uses `memmove` for overlapping memory safety

### Binary Safety (Embedded Null Bytes)

```c
dString_t* str = d_InitString();

// Append data with embedded nulls using explicit length
const char binary_data[] = {'H', 'e', 'l', '\0', 'l', 'o'};
d_AppendToString(str, binary_data, 6);  // Must specify length!

printf("Length: %zu\n", d_GetLengthOfString(str));  // Output: 6

// Comparison handles embedded nulls correctly
dString_t* str2 = d_CloneString(str);
int cmp = d_CompareStrings(str, str2);  // Uses memcmp with length
printf("Equal: %s\n", cmp == 0 ? "yes" : "no");  // Output: yes

d_DestroyString(str);
d_DestroyString(str2);
```

**Key Points:**
- Use explicit `len` parameter (not 0) for binary data
- `d_CompareStrings()` uses `memcmp` with length awareness
- String functions that use `strlen()` won't work correctly

---

## Complete API Reference

### Core Functions

| Function | Purpose | Returns |
|----------|---------|---------|
| `d_InitString()` | Create new string | `dString_t*` |
| `d_DestroyString(sb)` | Free memory | `void` |
| `d_CloneString(source)` | Deep copy | `dString_t*` |
| `d_SetString(str, content, flags)` | Replace content | `int` (0=success) |
| `d_ClearString(sb)` | Empty the string | `void` |
| `d_GetLengthOfString(sb)` | Get length | `size_t` |
| `d_PeekString(sb)` | Get read-only pointer | `const char*` |
| `d_DumpString(sb, len)` | Get owned copy | `char*` (caller frees) |

### Appending Content

| Function | Purpose |
|----------|---------|
| `d_AppendToString(sb, str, len)` | Append C-string (len=0 for auto) |
| `d_AppendToStringN(sb, str, max_len)` | Append at most N chars |
| `d_AppendCharToString(sb, c)` | Append single character |
| `d_AppendIntToString(sb, val)` | Append integer as text |
| `d_AppendFloatToString(sb, val, decimals)` | Append float with precision |
| `d_FormatString(sb, format, ...)` | Printf-style formatting |

### Modification

| Function | Purpose |
|----------|---------|
| `d_TruncateString(sb, len)` | Cut to length |
| `d_DropString(sb, len)` | Remove from beginning |

### Python-Style

| Function | Purpose |
|----------|---------|
| `d_SliceString(sb, text, start, end)` | Extract substring with indices |
| `d_JoinStrings(sb, strings, count, sep)` | Join array with separator |
| `d_SplitString(text, delimiter)` | Split into array (returns `dArray_t*`) |
| `d_FreeSplitStringArray(array)` | Free split result |

### Formatting

| Function | Purpose |
|----------|---------|
| `d_PadLeftString(sb, text, width, pad_char)` | Right-align with padding |
| `d_PadRightString(sb, text, width, pad_char)` | Left-align with padding |
| `d_PadCenterString(sb, text, width, pad_char)` | Center with padding |
| `d_RepeatString(sb, character, count)` | Repeat char N times |
| `d_AppendProgressBarToString(sb, cur, max, w, fill, empty)` | ASCII progress bar |
| `d_ApplyTemplateToString(sb, tmplt, keys, vals, count)` | Template substitution |

### Comparison

| Function | Purpose | Returns |
|----------|---------|---------|
| `d_CompareStrings(str1, str2)` | Compare two dString_t | `int` (<0, 0, >0) |
| `d_CompareStringToCString(d_str, c_str)` | Compare with C-string | `int` (<0, 0, >0) |

### Utility

| Function | Purpose | Returns |
|----------|---------|---------|
| `d_CreateStringFromFile(filename)` | Load file contents | `char*` (caller frees) |
| `d_IsStringInvalid(s)` | Check if NULL/empty | `bool` |

---

## Best Practices

### ✅ Memory Management

```c
// GOOD: Always check for NULL
dString_t* str = d_InitString();
if (str == NULL) {
    return -1;
}

// GOOD: Always destroy when done
d_DestroyString(str);
```

```c
// GOOD: Free split results
dArray_t* parts = d_SplitString(text, ",");
if (parts) {
    // ... use parts ...
    d_FreeSplitStringArray(parts);  // Essential!
}
```

```c
// GOOD: Free dumped strings
char* copy = d_DumpString(str, NULL);
if (copy) {
    // ... use copy ...
    free(copy);  // You own this!
}
```

### ✅ Performance Tips

```c
// GOOD: Use length parameter for known-length strings
d_AppendToString(sb, buffer, buffer_len);  // Skips strlen()

// AVOID: Letting it call strlen() unnecessarily
d_AppendToString(sb, buffer, 0);  // Calls strlen() internally
```

```c
// GOOD: Reuse cleared strings instead of destroy/recreate
d_ClearString(str);  // Memory retained for reuse
d_AppendToString(str, "new content", 0);

// AVOID: Unnecessary allocation churn
d_DestroyString(str);
str = d_InitString();
```

```c
// GOOD: Use d_CompareStringToCString for C-string comparisons
if (d_CompareStringToCString(str, "constant") == 0) { ... }

// AVOID: Creating temporary dString_t
dString_t* temp = d_InitString();
d_SetString(temp, "constant", 0);
d_CompareStrings(str, temp);
d_DestroyString(temp);  // Wasteful!
```

### ✅ Safety

```c
// GOOD: Never modify internals directly
// NEVER DO THIS: str->len = 0;  ❌
// USE THIS INSTEAD:
d_ClearString(str);  ✅
```

```c
// GOOD: Don't hold pointers across modifications
const char* ptr = d_PeekString(str);
d_AppendToString(str, "more", 0);  // ptr is now INVALID!
// Use ptr here ❌ - undefined behavior

// GOOD: Re-get pointer after modifications
const char* safe_ptr = d_PeekString(str);  ✅
```

```c
// GOOD: Use d_DumpString() for persistent copies
const char* temp = d_PeekString(str);  // Temporary view
char* owned = d_DumpString(str, NULL);  // Owned copy
d_DestroyString(str);
// temp is invalid ❌
// owned is still valid ✅
free(owned);
```

### ✅ Common Patterns

**Building complex strings:**
```c
dString_t* msg = d_InitString();
d_FormatString(msg, "[%s] ", log_level);
d_FormatString(msg, "%s:%d - ", filename, line_number);
d_AppendToString(msg, user_message, 0);
printf("%s\n", d_PeekString(msg));
d_DestroyString(msg);
```

**String accumulation in loops:**
```c
dString_t* result = d_InitString();
for (int i = 0; i < count; i++) {
    d_AppendIntToString(result, values[i]);
    if (i < count - 1) {
        d_AppendToString(result, ", ", 0);
    }
}
// Or use d_JoinStrings for this pattern!
d_DestroyString(result);
```

**CSV parsing:**
```c
dArray_t* fields = d_SplitString(csv_line, ",");
for (size_t i = 0; i < fields->count; i++) {
    dString_t** field = (dString_t**)d_IndexDataFromArray(fields, i);
    process_field(d_PeekString(*field));
}
d_FreeSplitStringArray(fields);
```

---

## Quick Reference Card

| Task | Function |
|------|----------|
| **Create** | `d_InitString()` |
| **Destroy** | `d_DestroyString(sb)` |
| **Append text** | `d_AppendToString(sb, str, len)` |
| **Append number** | `d_AppendIntToString(sb, n)` |
| **Format (printf)** | `d_FormatString(sb, fmt, ...)` |
| **Get contents** | `d_PeekString(sb)` |
| **Get length** | `d_GetLengthOfString(sb)` |
| **Clear** | `d_ClearString(sb)` |
| **Slice** | `d_SliceString(sb, text, start, end)` |
| **Split** | `d_SplitString(text, delim)` |
| **Join** | `d_JoinStrings(sb, arr, n, sep)` |
| **Compare** | `d_CompareStrings(s1, s2)` |
| **Load file** | `d_CreateStringFromFile(path)` |

---

## Examples Gallery

### Example 1: Building a Log Message

```c
dString_t* log = d_InitString();
d_AppendToString(log, "[ERROR] ", 0);
d_FormatString(log, "Failed to open file '%s': ", filename);
d_FormatString(log, "errno=%d", errno);
fprintf(stderr, "%s\n", d_PeekString(log));
d_DestroyString(log);
```

### Example 2: Creating a Table Header

```c
dString_t* header = d_InitString();
d_RepeatString(header, '=', 50);
d_AppendCharToString(header, '\n');
d_PadCenterString(header, "GAME STATISTICS", 50, ' ');
d_AppendCharToString(header, '\n');
d_RepeatString(header, '=', 50);
printf("%s\n", d_PeekString(header));
d_DestroyString(header);
```

### Example 3: Parsing Configuration

```c
char* config = d_CreateStringFromFile("config.txt");
if (config) {
    dArray_t* lines = d_SplitString(config, "\n");
    for (size_t i = 0; i < lines->count; i++) {
        dString_t** line = (dString_t**)d_IndexDataFromArray(lines, i);
        dArray_t* parts = d_SplitString(d_PeekString(*line), "=");
        if (parts->count == 2) {
            dString_t** key = (dString_t**)d_IndexDataFromArray(parts, 0);
            dString_t** val = (dString_t**)d_IndexDataFromArray(parts, 1);
            printf("Config: %s = %s\n", d_PeekString(*key), d_PeekString(*val));
        }
        d_FreeSplitStringArray(parts);
    }
    d_FreeSplitStringArray(lines);
    free(config);
}
```

### Example 4: Dynamic Menu Generation

```c
dString_t* menu = d_InitString();
const char* options[] = {"New Game", "Load Game", "Settings", "Quit"};
int selection = 2;

d_PadCenterString(menu, "MAIN MENU", 40, '=');
d_AppendCharToString(menu, '\n');

for (int i = 0; i < 4; i++) {
    d_AppendToString(menu, i == selection ? " > " : "   ", 0);
    d_AppendToString(menu, options[i], 0);
    d_AppendCharToString(menu, '\n');
}

printf("%s", d_PeekString(menu));
d_DestroyString(menu);
```

---

**🏗️ Part of the Daedalus Library**
*Master-crafted tools for the MIDAS Toolchain*

For more documentation, see:
- [Dynamic Arrays](Usage-Arrays.md)
- [Hash Tables](Usage-Tables.md)
- [Logging System](Usage-Logging.md)
