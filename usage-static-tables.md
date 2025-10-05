# Static Hash Tables (`dStaticTable_t`) - Usage Guide

## Table of Contents
- [Overview](#overview)
- [Quick Start](#quick-start)
- [Core Operations](#core-operations)
- [Utility Functions](#utility-functions)
- [File Persistence](#file-persistence)
- [Advanced Features](#advanced-features)
- [Built-in Hash & Compare Functions](#built-in-hash--compare-functions)
- [Complete API Reference](#complete-api-reference)
- [Static vs Dynamic Tables](#static-vs-dynamic-tables)
- [Best Practices](#best-practices)

---

## Overview

**`dStaticTable_t`** is a fixed-structure hash table implementation with an immutable key set. Unlike `dTable_t`, keys are set once during initialization and cannot be added or removed—only values can be updated. This design provides better memory layout predictability and cache performance for scenarios where the complete key structure is known in advance.

### When to Use

- Configuration tables (known keys at compile-time)
- Fixed enum-to-data mappings
- Lookup tables with predetermined keys
- Game state tables (fixed entity types)
- Static resource mappings
- Embedded systems (predictable memory)
- Performance-critical fixed mappings

### Structure Definition

```c
typedef struct {
    dArray_t* buckets;            // Array of linked list buckets
    size_t num_buckets;           // Fixed total number of buckets
    size_t num_keys;              // Fixed number of keys (immutable)
    size_t key_size;              // Size of keys in bytes
    size_t value_size;            // Size of values in bytes
    dTableHashFunc hash_func;     // Hash function pointer
    dTableCompareFunc compare_func; // Compare function pointer
    bool is_initialized;          // Initialization status flag
} dStaticTable_t;
```

> ⚠️ **Warning:** Never modify these fields directly. Always use the provided API functions.

---

## Quick Start

### Basic Lifecycle

```c
#include <Daedalus.h>

// 1. Define fixed keys and initial values
int keys[] = {1, 2, 3, 4, 5};
char* values[] = {"one", "two", "three", "four", "five"};

// 2. Create arrays of pointers (required by API)
size_t num_keys = 5;
const void* key_ptrs[5];
const void* value_ptrs[5];

for (size_t i = 0; i < num_keys; i++) {
    key_ptrs[i] = &keys[i];
    value_ptrs[i] = &values[i];
}

// 3. Initialize static table with fixed key set
dStaticTable_t* table = d_InitStaticTable(
    sizeof(int),        // key_size
    sizeof(char*),      // value_size
    d_HashInt,          // hash_func
    d_CompareInt,       // compare_func
    16,                 // num_buckets
    key_ptrs,           // keys array
    value_ptrs,         // initial_values array
    num_keys            // number of keys
);

// 4. Update values (keys are immutable)
int key = 1;
char* new_value = "ONE";
d_SetValueInStaticTable(table, &key, &new_value);

// 5. Retrieve values
char** result = (char**)d_GetValueInStaticTable(table, &key);
if (result) {
    printf("Value: %s\n", *result);  // Output: ONE
}

// 6. Clean up
d_DestroyStaticTable(&table);  // table is now NULL
```

### Quick Example: Game Configuration

```c
// Configuration keys (enum-based)
typedef enum {
    CONFIG_WINDOW_WIDTH,
    CONFIG_WINDOW_HEIGHT,
    CONFIG_VOLUME,
    CONFIG_DIFFICULTY,
    CONFIG_MAX_FPS
} ConfigKey;

// Initialize configuration table
ConfigKey keys[] = {
    CONFIG_WINDOW_WIDTH,
    CONFIG_WINDOW_HEIGHT,
    CONFIG_VOLUME,
    CONFIG_DIFFICULTY,
    CONFIG_MAX_FPS
};

int defaults[] = {1920, 1080, 75, 2, 60};

const void* key_ptrs[5];
const void* value_ptrs[5];

for (int i = 0; i < 5; i++) {
    key_ptrs[i] = &keys[i];
    value_ptrs[i] = &defaults[i];
}

dStaticTable_t* config = d_InitStaticTable(
    sizeof(ConfigKey), sizeof(int),
    d_HashInt, d_CompareInt, 8,
    key_ptrs, value_ptrs, 5
);

// Update configuration
int new_width = 2560;
ConfigKey width_key = CONFIG_WINDOW_WIDTH;
d_SetValueInStaticTable(config, &width_key, &new_width);

// Read configuration
int* width = (int*)d_GetValueInStaticTable(config, &width_key);
printf("Window width: %d\n", *width);  // Output: 2560

d_DestroyStaticTable(&config);
```

---

## Core Operations

### Creating and Destroying

```c
// Prepare keys and values
int keys[] = {10, 20, 30};
float values[] = {1.1f, 2.2f, 3.3f};
size_t count = 3;

const void* key_ptrs[3];
const void* value_ptrs[3];
for (size_t i = 0; i < count; i++) {
    key_ptrs[i] = &keys[i];
    value_ptrs[i] = &values[i];
}

// Create static table
dStaticTable_t* table = d_InitStaticTable(
    sizeof(int),        // key_size
    sizeof(float),      // value_size
    d_HashInt,         // hash_func
    d_CompareInt,      // compare_func
    8,                 // num_buckets (should be optimized for key count)
    key_ptrs,          // keys
    value_ptrs,        // initial_values
    count              // num_keys
);

if (table == NULL) {
    fprintf(stderr, "Failed to create static table\n");
    return -1;
}

// ... use table ...

// Clean up (sets pointer to NULL)
d_DestroyStaticTable(&table);
// table is now NULL
```

**Creation Parameters:**
- `key_size`: Size of keys in bytes (must be > 0)
- `value_size`: Size of values in bytes (must be > 0)
- `hash_func`: Function to hash keys
- `compare_func`: Function to compare keys
- `num_buckets`: Number of buckets for collision resolution
- `keys`: Array of pointers to key data
- `initial_values`: Array of pointers to initial value data
- `num_keys`: Number of elements in keys and initial_values arrays

**Important Notes:**
- Returns `NULL` on allocation failure or duplicate keys
- Keys and values arrays must have exactly `num_keys` elements
- `d_DestroyStaticTable` takes `dStaticTable_t**` and nullifies the pointer
- All memory is freed on destroy

**⚠️ CRITICAL:** The arrays `keys` and `initial_values` MUST contain exactly `num_keys` elements. C cannot validate array sizes at runtime—mismatched sizes cause undefined behavior!

### Updating Values

```c
dStaticTable_t* table = /* ... initialized ... */;

// Update existing key's value
int key = 20;
float new_value = 9.9f;

if (d_SetValueInStaticTable(table, &key, &new_value) == 0) {
    printf("Value updated successfully\n");
} else {
    printf("Key not found - cannot add new keys!\n");
}

// Verify update
float* result = (float*)d_GetValueInStaticTable(table, &key);
printf("Updated value: %.1f\n", *result);  // Output: 9.9
```

**Set Value Behavior:**
- Returns `0` on success, `1` on failure/key not found
- **Cannot add new keys** - only updates existing keys
- Replaces value data for existing keys
- Fails if key doesn't exist in fixed key set
- Average case: O(1)

> ⚠️ **Warning:** Unlike `dTable_t`, attempting to set a non-existent key will fail. The key set is immutable.

### Retrieving Values

```c
// Retrieve value by key
int key = 10;
float* value = (float*)d_GetValueInStaticTable(table, &key);

if (value != NULL) {
    printf("Found: %.1f\n", *value);
} else {
    printf("Key not found\n");
}

// Modify value in place
if (value) {
    *value += 10.0f;  // Direct modification allowed
}
```

**Get Behavior:**
- Returns pointer to internal value data
- Returns `NULL` if key not found
- Pointer valid until table is modified or destroyed
- Can modify value through returned pointer
- Average case: O(1)

> ⚠️ **Warning:** Pointer becomes invalid after value updates (calls to `d_SetValueInStaticTable`).

### Checking Key Existence

```c
int key = 20;

if (d_CheckForKeyInStaticTable(table, &key) == 0) {
    printf("Key exists\n");
} else {
    printf("Key not found\n");
}
```

**Returns:**
- `0` if key exists
- `1` if key not found or error

**Use Case:** Validate key before operations or check if key was included in initialization.

---

## Utility Functions

### Getting Key Count

```c
size_t total_keys = d_GetKeyCountOfStaticTable(table);
printf("Table has %zu fixed keys\n", total_keys);

// This count never changes after initialization
```

Returns the fixed number of keys (immutable value).

### Getting All Keys

```c
dArray_t* all_keys = d_GetAllKeysFromStaticTable(table);

if (all_keys) {
    printf("All keys: ");
    for (size_t i = 0; i < all_keys->count; i++) {
        int* key = (int*)d_IndexDataFromArray(all_keys, i);
        printf("%d ", *key);
    }
    printf("\n");

    // IMPORTANT: Destroy the array!
    d_DestroyArray(all_keys);
}
```

**Function:**
```c
dArray_t* d_GetAllKeysFromStaticTable(const dStaticTable_t* table);
```

**Behavior:**
- Returns newly allocated `dArray_t*` with copied keys
- Returns `NULL` on failure
- Caller must destroy array with `d_DestroyArray`
- Order is undefined (hash table iteration order)

**Use Cases:**
- Iterating all entries
- Exporting table contents
- Validating key membership

### Getting All Values

```c
dArray_t* all_values = d_GetAllValuesFromStaticTable(table);

if (all_values) {
    for (size_t i = 0; i < all_values->count; i++) {
        float* val = (float*)d_IndexDataFromArray(all_values, i);
        printf("%.1f ", *val);
    }
    printf("\n");

    d_DestroyArray(all_values);
}
```

Same behavior as `d_GetAllKeysFromStaticTable` but returns values.

### Clearing Table

```c
// Clear all entries but keep structure
d_ClearStaticTable(table);

// Table is now empty and uninitialized
// Can be reinitialized with d_InitStaticTable if needed
```

**Clear vs Destroy:**
- `d_ClearStaticTable`: Empties table, sets to uninitialized state, preserves structure
- `d_DestroyStaticTable`: Frees everything, pointer becomes NULL

**When to Use:**
- Reusing table structure with different data
- Conditional reinitialization
- Memory cleanup while preserving allocation

---

## File Persistence

### Saving to File

```c
dStaticTable_t* config = /* ... initialized ... */;

// Save to binary file
if (d_SaveStaticTableToFile("config.dat", config) == 0) {
    printf("Configuration saved\n");
} else {
    fprintf(stderr, "Failed to save\n");
}
```

**Binary File Format:**
- Magic number: `0xDAEDDDCD` (Daedalus Static Table)
- Version: `1` (uint32_t)
- Key size: (size_t)
- Value size: (size_t)
- Bucket count: (size_t)
- Key count: (size_t)
- Key-value pairs: raw bytes (num_keys pairs)

**Save Features:**
- Validates table is initialized before saving
- Writes all metadata and key-value pairs
- Returns `0` on success, `1` on failure
- Creates binary file readable by `d_LoadStaticTableFromFile`

> ⚠️ **Note:** Hash and compare functions cannot be saved. They must be provided when loading.

### Loading from File

```c
// Load saved table (must provide hash and compare functions)
dStaticTable_t* loaded = d_LoadStaticTableFromFile(
    "config.dat",
    d_HashInt,
    d_CompareInt
);

if (loaded == NULL) {
    fprintf(stderr, "Failed to load configuration\n");
    return -1;
}

printf("Loaded table: %zu keys, %zu buckets\n",
       d_GetKeyCountOfStaticTable(loaded),
       loaded->num_buckets);

// Use loaded table
int key = 10;
float* value = (float*)d_GetValueInStaticTable(loaded, &key);
if (value) {
    printf("Loaded value: %.1f\n", *value);
}

d_DestroyStaticTable(&loaded);
```

**Load Behavior:**
- Validates magic number and version
- Checks metadata consistency
- Allocates new table with original dimensions
- Returns `NULL` on any error
- Hash/compare functions must match original table

**Error Handling:**
- Invalid magic number → corrupted file
- Unsupported version → incompatible format
- Invalid metadata → malformed file
- Allocation failure → out of memory

---

## Advanced Features

### Bucket Distribution Statistics

```c
size_t min, max, empty;
float avg;

if (d_GetStaticTableStats(table, &min, &max, &avg, &empty) == 0) {
    printf("=== Bucket Distribution ===\n");
    printf("Min entries per bucket: %zu\n", min);
    printf("Max entries per bucket: %zu\n", max);
    printf("Avg entries per bucket: %.2f\n", avg);
    printf("Empty buckets: %zu\n", empty);
    printf("Total buckets: %zu\n", table->num_buckets);

    // Ideal: avg close to (num_keys / num_buckets), max-min small
    float ideal_avg = (float)table->num_keys / (float)table->num_buckets;
    printf("Load factor: %.2f (ideal: %.2f)\n", avg, ideal_avg);
}
```

**Statistics Function:**
```c
int d_GetStaticTableStats(const dStaticTable_t* table,
                          size_t* min_entries,
                          size_t* max_entries,
                          float* avg_entries,
                          size_t* empty_buckets);
```

**Parameters (all optional, can be NULL):**
- `min_entries`: Minimum entries in any bucket
- `max_entries`: Maximum entries in any bucket
- `avg_entries`: Average entries per bucket
- `empty_buckets`: Count of empty buckets

**Use Cases:**
- Performance analysis
- Hash function quality evaluation
- Bucket count optimization
- Identifying collision hotspots

**Interpreting Results:**
- **Good distribution**: `max - min` is small, few empty buckets
- **Poor distribution**: Large `max`, many empty buckets, uneven avg
- **Optimal buckets**: `avg ≈ 1-2`, `max ≤ 3-4`

### Rebucketing for Optimization

```c
dStaticTable_t* original = /* ... initialized with 8 buckets ... */;

// Analyze current distribution
size_t min, max, empty;
float avg;
d_GetStaticTableStats(original, &min, &max, &avg, &empty);
printf("Original: avg=%.2f, max=%zu, empty=%zu\n", avg, max, empty);

// Create optimized version with more buckets
dStaticTable_t* optimized = d_RebucketStaticTable(original, 32);

// Check improved distribution
d_GetStaticTableStats(optimized, &min, &max, &avg, &empty);
printf("Optimized: avg=%.2f, max=%zu, empty=%zu\n", avg, max, empty);

// Use optimized table
// ...

// Clean up both
d_DestroyStaticTable(&optimized);
d_DestroyStaticTable(&original);
```

**Rebucket Features:**
- Creates new table with different bucket count
- Redistributes all keys and values
- Source table remains unchanged
- Returns `NULL` on failure
- Useful for performance tuning

**When to Rebucket:**
- After analyzing statistics showing poor distribution
- When `max_entries` is too high (>5)
- When many empty buckets waste memory
- For production optimization based on profiling

**Bucket Count Guidelines:**
- Start with power of 2 near key count
- For 10 keys: try 8, 16, 32 buckets
- For 100 keys: try 64, 128, 256 buckets
- Balance: fewer collisions vs memory usage

### Cloning Tables

```c
dStaticTable_t* original = /* ... initialized ... */;

// Create independent deep copy
dStaticTable_t* clone = d_CloneStaticTable(original);

if (clone) {
    // Clone has same keys, values, buckets, hash/compare functions
    // But is completely independent - no shared memory

    // Modify clone without affecting original
    int key = 10;
    float new_val = 99.9f;
    d_SetValueInStaticTable(clone, &key, &new_val);

    // Original unchanged
    float* orig_val = (float*)d_GetValueInStaticTable(original, &key);
    float* clone_val = (float*)d_GetValueInStaticTable(clone, &key);
    printf("Original: %.1f, Clone: %.1f\n", *orig_val, *clone_val);

    d_DestroyStaticTable(&clone);
}

d_DestroyStaticTable(&original);
```

**Clone Features:**
- Deep copy of all keys and values
- Same bucket count and functions
- Completely independent memory
- Returns `NULL` on failure

**Use Cases:**
- Creating snapshots/backups
- Thread-safe independent copies
- Testing modifications without affecting original
- Implementing undo/redo

### Iterating with Callback

```c
// Callback function
void print_entry(const void* key, size_t key_size,
                 const void* value, size_t value_size,
                 void* user_data) {
    const int* k = (const int*)key;
    const float* v = (const float*)value;
    printf("Key %d: Value %.1f\n", *k, *v);
}

// Iterate over all entries
d_IterateStaticTable(table, print_entry, NULL);

// Output:
// Key 10: Value 1.1
// Key 20: Value 9.9
// Key 30: Value 3.3
```

**With User Data:**
```c
typedef struct {
    float sum;
    size_t count;
} Stats;

void sum_values(const void* key, size_t key_size,
                const void* value, size_t value_size,
                void* user_data) {
    const float* v = (const float*)value;
    Stats* stats = (Stats*)user_data;
    stats->sum += *v;
    stats->count++;
}

Stats stats = {0.0f, 0};
d_IterateStaticTable(table, sum_values, &stats);
printf("Average: %.2f\n", stats.sum / stats.count);
```

**Iterator Callback Signature:**
```c
typedef void (*dTableIteratorFunc)(
    const void* key,
    size_t key_size,
    const void* value,
    size_t value_size,
    void* user_data
);
```

---

## Built-in Hash & Compare Functions

Static tables use the same hash and compare functions as dynamic tables. See [Dynamic Hash Tables](Usage-Tables.md#built-in-hash--compare-functions) for complete documentation.

**Quick Reference:**

| Type | Hash Function | Compare Function |
|------|---------------|------------------|
| Integer | `d_HashInt` | `d_CompareInt` |
| String (char**) | `d_HashString` | `d_CompareString` |
| String Literal | `d_HashStringLiteral` | `d_CompareStringLiteral` |
| Float | `d_HashFloat` | `d_CompareFloat` |
| Binary (generic) | `d_HashBinary` | `d_CompareBinary` |
| Case-insensitive | `d_HashStringCaseInsensitive` | `d_CompareStringCaseInsensitive` |

**Example with Strings:**
```c
char* keys[] = {"width", "height", "fps"};
int values[] = {1920, 1080, 60};

const void* key_ptrs[3];
const void* value_ptrs[3];
for (int i = 0; i < 3; i++) {
    key_ptrs[i] = &keys[i];
    value_ptrs[i] = &values[i];
}

dStaticTable_t* config = d_InitStaticTable(
    sizeof(char*), sizeof(int),
    d_HashString, d_CompareString,  // String functions
    8, key_ptrs, value_ptrs, 3
);
```

---

## Complete API Reference

### Core Functions

| Function | Purpose | Returns |
|----------|---------|---------|
| `d_InitStaticTable(key_size, value_size, hash, cmp, buckets, keys, values, count)` | Create new static table | `dStaticTable_t*` or `NULL` |
| `d_DestroyStaticTable(&table)` | Free all memory | `0` on success, `1` on failure |

### Value Operations

| Function | Purpose | Returns |
|----------|---------|---------|
| `d_SetValueInStaticTable(table, key, value)` | Update existing key's value | `0` on success, `1` on failure |
| `d_GetValueInStaticTable(table, key)` | Retrieve value pointer | `void*` or `NULL` |
| `d_CheckForKeyInStaticTable(table, key)` | Check key existence | `0` if exists, `1` if not |

### Utility Functions

| Function | Purpose | Returns |
|----------|---------|---------|
| `d_GetKeyCountOfStaticTable(table)` | Get fixed key count | `size_t` |
| `d_GetAllKeysFromStaticTable(table)` | Get array of all keys | `dArray_t*` or `NULL` |
| `d_GetAllValuesFromStaticTable(table)` | Get array of all values | `dArray_t*` or `NULL` |
| `d_ClearStaticTable(table)` | Remove all entries | `0` on success, `1` on failure |

### Advanced Functions

| Function | Purpose | Returns |
|----------|---------|---------|
| `d_GetStaticTableStats(table, min, max, avg, empty)` | Get distribution stats | `0` on success, `1` on failure |
| `d_RebucketStaticTable(table, new_buckets)` | Create copy with new buckets | `dStaticTable_t*` or `NULL` |
| `d_CloneStaticTable(table)` | Deep copy table | `dStaticTable_t*` or `NULL` |
| `d_IterateStaticTable(table, callback, data)` | Iterate with callback | `0` on success, `1` on failure |

### Persistence

| Function | Purpose | Returns |
|----------|---------|---------|
| `d_SaveStaticTableToFile(filename, table)` | Save to binary file | `0` on success, `1` on failure |
| `d_LoadStaticTableFromFile(filename, hash, cmp)` | Load from binary file | `dStaticTable_t*` or `NULL` |

---

## Static vs Dynamic Tables

### Key Differences

| Feature | dStaticTable_t | dTable_t |
|---------|----------------|----------|
| **Key insertion** | ❌ Only at init | ✅ Anytime |
| **Key removal** | ❌ Not supported | ✅ Supported |
| **Value updates** | ✅ Yes | ✅ Yes |
| **Automatic rehashing** | ❌ No | ✅ Yes (load factor) |
| **Manual rebucketing** | ✅ Via d_RebucketStaticTable | ✅ Via d_RehashTable |
| **Memory predictability** | ✅ Fixed | ⚠️ Dynamic |
| **Use case** | Fixed key structures | Dynamic mappings |

### When to Use Static Tables

✅ **Use `dStaticTable_t` when:**
- Complete key set known at compile-time or initialization
- Keys never change during runtime
- Need predictable memory usage
- Configuration/settings tables
- Enum-to-data mappings
- Embedded systems
- Performance-critical fixed mappings

✅ **Advantages:**
- No load factor checks (faster updates)
- Predictable memory layout
- Better cache locality
- No surprise reallocations
- Simpler mental model

### When to Use Dynamic Tables

✅ **Use `dTable_t` when:**
- Keys added/removed at runtime
- Size unknown at initialization
- Need full CRUD operations
- Dynamic user data
- Flexible data structures

✅ **Advantages:**
- Full flexibility
- Automatic growth
- Key removal support
- No initialization complexity

### Comparison Example

**Static Table (Configuration):**
```c
// Keys known at compile-time
ConfigKey keys[] = {CONFIG_WIDTH, CONFIG_HEIGHT, CONFIG_VOLUME};
int defaults[] = {1920, 1080, 75};

// Initialize once with all keys
dStaticTable_t* config = d_InitStaticTable(...);

// Only update values
d_SetValueInStaticTable(config, &CONFIG_WIDTH, &new_width);
```

**Dynamic Table (User Scores):**
```c
// Start empty
dTable_t* scores = d_InitTable(sizeof(char*), sizeof(int), ..., 16);

// Add users dynamically
d_SetDataInTable(scores, &"alice", &score_alice);
d_SetDataInTable(scores, &"bob", &score_bob);

// Remove users
d_RemoveDataFromTable(scores, &"alice");
```

---

## Best Practices

### ✅ Bucket Sizing

```c
// GOOD: Bucket count near key count (power of 2)
size_t num_keys = 25;
size_t buckets = 32;  // Next power of 2 above 25
dStaticTable_t* table = d_InitStaticTable(..., buckets, ...);

// AVOID: Too few buckets (high collision rate)
dStaticTable_t* bad = d_InitStaticTable(..., 2, ...);  // 25 keys in 2 buckets!

// GOOD: Use statistics to optimize
size_t max_collisions;
d_GetStaticTableStats(table, NULL, &max_collisions, NULL, NULL);
if (max_collisions > 5) {
    // Rebucket with more buckets
    dStaticTable_t* optimized = d_RebucketStaticTable(table, 64);
    d_DestroyStaticTable(&table);
    table = optimized;
}
```

**Guidelines:**
- Small (<50 keys): 32-64 buckets
- Medium (50-500): 128-256 buckets
- Large (500+): 512-1024 buckets
- Aim for avg 1-2 entries per bucket
- Use stats to verify distribution

### ✅ Array Initialization

```c
// GOOD: Safe array size calculation
int keys[] = {1, 2, 3, 4, 5};
float values[] = {1.1f, 2.2f, 3.3f, 4.4f, 5.5f};
size_t count = sizeof(keys) / sizeof(keys[0]);  // Automatic size

const void* key_ptrs[5];  // Match array size
const void* value_ptrs[5];
for (size_t i = 0; i < count; i++) {
    key_ptrs[i] = &keys[i];
    value_ptrs[i] = &values[i];
}

// AVOID: Mismatched sizes (undefined behavior!)
// const void* key_ptrs[3];  // WRONG! Only 3 but have 5 keys
```

**Pattern for Safe Initialization:**
```c
#define NUM_CONFIGS 5

typedef struct {
    ConfigKey keys[NUM_CONFIGS];
    int values[NUM_CONFIGS];
    const void* key_ptrs[NUM_CONFIGS];
    const void* value_ptrs[NUM_CONFIGS];
} ConfigData;

ConfigData data = {
    .keys = {CONFIG_WIDTH, CONFIG_HEIGHT, /*...*/},
    .values = {1920, 1080, /*...*/}
};

for (size_t i = 0; i < NUM_CONFIGS; i++) {
    data.key_ptrs[i] = &data.keys[i];
    data.value_ptrs[i] = &data.values[i];
}

dStaticTable_t* config = d_InitStaticTable(
    sizeof(ConfigKey), sizeof(int),
    d_HashInt, d_CompareInt, 16,
    data.key_ptrs, data.value_ptrs, NUM_CONFIGS
);
```

### ✅ Memory Management

```c
// GOOD: Always destroy tables
dStaticTable_t* table = d_InitStaticTable(...);
// ... use table ...
d_DestroyStaticTable(&table);
// table is now NULL

// GOOD: Destroy arrays from GetAll functions
dArray_t* keys = d_GetAllKeysFromStaticTable(table);
// ... use keys ...
d_DestroyArray(keys);

// AVOID: Memory leak
dArray_t* keys = d_GetAllKeysFromStaticTable(table);
// ... use keys ...
// LEAK! Forgot to destroy array
```

### ✅ Error Handling

```c
// GOOD: Check for NULL on creation
dStaticTable_t* table = d_InitStaticTable(...);
if (table == NULL) {
    fprintf(stderr, "Failed to create table\n");
    return -1;
}

// GOOD: Check return values
if (d_SetValueInStaticTable(table, &key, &val) != 0) {
    fprintf(stderr, "Key not found - cannot add to static table\n");
}

// GOOD: Check for NULL on retrieval
void* result = d_GetValueInStaticTable(table, &key);
if (result == NULL) {
    printf("Key not in fixed key set\n");
} else {
    // Use result
}
```

### ✅ Pointer Lifetime

```c
// GOOD: Re-get pointers after modifications
int* val = (int*)d_GetValueInStaticTable(table, &key);
int x = *val;  // Safe - copy value

d_SetValueInStaticTable(table, &other_key, &other_val);

// val is now potentially invalid!
val = (int*)d_GetValueInStaticTable(table, &key);  // Get fresh pointer
int y = *val;  // Safe

// AVOID: Holding pointers across modifications
int* ptr = (int*)d_GetValueInStaticTable(table, &key);
d_SetValueInStaticTable(table, &new_key, &new_val);
*ptr = 42;  // DANGER: Undefined behavior if pointer invalidated
```

### ✅ File Persistence

```c
// GOOD: Version your file format in filename
d_SaveStaticTableToFile("config_v1.dat", table);

// GOOD: Validate loaded data
dStaticTable_t* loaded = d_LoadStaticTableFromFile("config_v1.dat", hash, cmp);
if (loaded == NULL) {
    d_LogInfo("Load failed, using defaults");
    loaded = create_default_config();
}

// GOOD: Use correct hash/compare functions
dStaticTable_t* loaded = d_LoadStaticTableFromFile(
    "config.dat",
    d_HashInt,      // Must match original
    d_CompareInt    // Must match original
);

// AVOID: Wrong functions (will fail lookups)
dStaticTable_t* bad = d_LoadStaticTableFromFile(
    "config.dat",
    d_HashString,   // WRONG! Original used d_HashInt
    d_CompareString
);
```

### ✅ Performance Optimization

```c
// GOOD: Analyze distribution before deployment
void analyze_table(dStaticTable_t* table) {
    size_t min, max, empty;
    float avg;
    d_GetStaticTableStats(table, &min, &max, &avg, &empty);

    printf("Bucket distribution:\n");
    printf("  Min: %zu, Max: %zu, Avg: %.2f\n", min, max, avg);
    printf("  Empty buckets: %zu/%zu\n", empty, table->num_buckets);

    if (max > 5) {
        printf("WARNING: High collision rate! Consider rebucketing.\n");
    }

    if (empty > table->num_buckets / 2) {
        printf("WARNING: Many empty buckets! Consider fewer buckets.\n");
    }
}

// GOOD: Rebucket if needed
if (max_collisions > 5) {
    dStaticTable_t* optimized = d_RebucketStaticTable(table, table->num_buckets * 2);
    d_DestroyStaticTable(&table);
    table = optimized;
}
```

### ⚠️ Common Pitfalls

**DON'T try to add new keys:**
```c
// WRONG ❌ - Static tables have immutable key sets
int new_key = 999;
int value = 42;
d_SetValueInStaticTable(table, &new_key, &value);  // FAILS if key doesn't exist!

// RIGHT ✅ - Only update existing keys
int existing_key = 10;  // Must be in original key set
d_SetValueInStaticTable(table, &existing_key, &value);  // Succeeds
```

**DON'T mismatch array sizes:**
```c
// WRONG ❌ - Undefined behavior
int keys[5] = {1, 2, 3, 4, 5};
float values[3] = {1.1f, 2.2f, 3.3f};  // Only 3 values!
// ... initialize with num_keys = 5 ... // Crashes or corrupts memory!

// RIGHT ✅ - Same size arrays
int keys[5] = {1, 2, 3, 4, 5};
float values[5] = {1.1f, 2.2f, 3.3f, 4.4f, 5.5f};
```

**DON'T use wrong hash/compare functions on load:**
```c
// WRONG ❌ - Functions don't match original
dStaticTable_t* original = d_InitStaticTable(..., d_HashInt, d_CompareInt, ...);
d_SaveStaticTableToFile("table.dat", original);

dStaticTable_t* loaded = d_LoadStaticTableFromFile(
    "table.dat",
    d_HashString,    // WRONG! Original used d_HashInt
    d_CompareString
);
// Lookups will fail!

// RIGHT ✅ - Same functions as original
dStaticTable_t* loaded = d_LoadStaticTableFromFile(
    "table.dat",
    d_HashInt,       // Matches original
    d_CompareInt
);
```

---

## Quick Reference Card

| Task | Code |
|------|------|
| **Create** | `d_InitStaticTable(key_sz, val_sz, hash, cmp, buckets, keys, vals, count)` |
| **Destroy** | `d_DestroyStaticTable(&table)` |
| **Update Value** | `d_SetValueInStaticTable(table, &key, &val)` |
| **Get Value** | `(Type*)d_GetValueInStaticTable(table, &key)` |
| **Check Key** | `d_CheckForKeyInStaticTable(table, &key) == 0` |
| **Key Count** | `d_GetKeyCountOfStaticTable(table)` |
| **Get All Keys** | `d_GetAllKeysFromStaticTable(table)` (destroy result!) |
| **Get All Values** | `d_GetAllValuesFromStaticTable(table)` (destroy result!) |
| **Clear** | `d_ClearStaticTable(table)` |
| **Stats** | `d_GetStaticTableStats(table, &min, &max, &avg, &empty)` |
| **Rebucket** | `d_RebucketStaticTable(table, new_buckets)` |
| **Clone** | `d_CloneStaticTable(table)` |
| **Iterate** | `d_IterateStaticTable(table, callback, data)` |
| **Save** | `d_SaveStaticTableToFile(filename, table)` |
| **Load** | `d_LoadStaticTableFromFile(filename, hash, cmp)` |

---

## Examples Gallery

### Example 1: Game Settings

```c
typedef enum {
    SETTING_VOLUME,
    SETTING_BRIGHTNESS,
    SETTING_DIFFICULTY,
    SETTING_MOUSE_SENS
} Setting;

Setting keys[] = {
    SETTING_VOLUME,
    SETTING_BRIGHTNESS,
    SETTING_DIFFICULTY,
    SETTING_MOUSE_SENS
};

int defaults[] = {75, 80, 2, 50};

const void* key_ptrs[4];
const void* value_ptrs[4];
for (int i = 0; i < 4; i++) {
    key_ptrs[i] = &keys[i];
    value_ptrs[i] = &defaults[i];
}

dStaticTable_t* settings = d_InitStaticTable(
    sizeof(Setting), sizeof(int),
    d_HashInt, d_CompareInt, 8,
    key_ptrs, value_ptrs, 4
);

// Update setting
int new_volume = 100;
d_SetValueInStaticTable(settings, &SETTING_VOLUME, &new_volume);

// Read setting
int* volume = (int*)d_GetValueInStaticTable(settings, &SETTING_VOLUME);
printf("Volume: %d%%\n", *volume);

// Save to file
d_SaveStaticTableToFile("settings.dat", settings);

d_DestroyStaticTable(&settings);
```

### Example 2: Entity Type Registry

```c
typedef enum {
    ENTITY_PLAYER,
    ENTITY_ENEMY,
    ENTITY_NPC,
    ENTITY_ITEM
} EntityType;

typedef struct {
    char name[32];
    int max_health;
    float speed;
} EntityData;

EntityType types[] = {ENTITY_PLAYER, ENTITY_ENEMY, ENTITY_NPC, ENTITY_ITEM};

EntityData data[] = {
    {"Player", 100, 5.0f},
    {"Enemy", 50, 3.0f},
    {"NPC", 100, 2.0f},
    {"Item", 1, 0.0f}
};

const void* type_ptrs[4];
const void* data_ptrs[4];
for (int i = 0; i < 4; i++) {
    type_ptrs[i] = &types[i];
    data_ptrs[i] = &data[i];
}

dStaticTable_t* registry = d_InitStaticTable(
    sizeof(EntityType), sizeof(EntityData),
    d_HashInt, d_CompareInt, 8,
    type_ptrs, data_ptrs, 4
);

// Lookup entity data
EntityData* enemy_data = (EntityData*)d_GetValueInStaticTable(registry, &ENTITY_ENEMY);
printf("Enemy: %s with %d HP, speed %.1f\n",
       enemy_data->name, enemy_data->max_health, enemy_data->speed);

d_DestroyStaticTable(&registry);
```

### Example 3: Optimizing Bucket Count

```c
// Start with conservative bucket count
dStaticTable_t* table = create_large_static_table(16);

// Analyze distribution
size_t min, max, empty;
float avg;
d_GetStaticTableStats(table, &min, &max, &avg, &empty);

printf("Initial stats: avg=%.2f, max=%zu, empty=%zu\n", avg, max, empty);

// If collisions too high, rebucket
if (max > 5) {
    printf("High collision rate detected. Rebucketing...\n");

    // Try different bucket counts
    for (size_t buckets = 32; buckets <= 128; buckets *= 2) {
        dStaticTable_t* test = d_RebucketStaticTable(table, buckets);
        d_GetStaticTableStats(test, &min, &max, &avg, &empty);

        printf("  %zu buckets: avg=%.2f, max=%zu, empty=%zu\n",
               buckets, avg, max, empty);

        if (max <= 3 && empty < buckets / 2) {
            printf("Optimal found at %zu buckets!\n", buckets);
            d_DestroyStaticTable(&table);
            table = test;
            break;
        }

        d_DestroyStaticTable(&test);
    }
}

// Use optimized table
// ...

d_DestroyStaticTable(&table);
```

### Example 4: Iterating for Validation

```c
typedef struct {
    int error_count;
    int min_value;
    int max_value;
} ValidationContext;

void validate_entry(const void* key, size_t key_size,
                   const void* value, size_t value_size,
                   void* user_data) {
    const int* k = (const int*)key;
    const int* v = (const int*)value;
    ValidationContext* ctx = (ValidationContext*)user_data;

    // Validate range
    if (*v < ctx->min_value || *v > ctx->max_value) {
        printf("ERROR: Key %d has out-of-range value %d\n", *k, *v);
        ctx->error_count++;
    }
}

// Validate all configuration values are in valid range
ValidationContext ctx = {0, 0, 100};  // Valid range: 0-100
d_IterateStaticTable(config_table, validate_entry, &ctx);

if (ctx.error_count > 0) {
    printf("Found %d invalid configuration values!\n", ctx.error_count);
} else {
    printf("All configuration values valid.\n");
}
```

---

**🏗️ Part of the Daedalus Library**
*Master-crafted tools for the MIDAS Toolchain*

For more documentation, see:
- [Dynamic Strings](Usage-Strings.md)
- [Dynamic Arrays](Usage-Arrays.md)
- [Dynamic Hash Tables](Usage-Tables.md)
- [Static Arrays](Usage-Static-Arrays.md)
- [Logging System](Usage-Logging.md)
