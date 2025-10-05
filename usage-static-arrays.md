# Static Arrays (`dStaticArray_t`) - Usage Guide

## Table of Contents
- [Overview](#overview)
- [Quick Start](#quick-start)
- [Core Operations](#core-operations)
- [Utility Functions](#utility-functions)
- [File Persistence](#file-persistence)
- [Iteration](#iteration)
- [Working with Different Types](#working-with-different-types)
- [Advanced Patterns](#advanced-patterns)
- [Complete API Reference](#complete-api-reference)
- [Best Practices](#best-practices)

---

## Overview

**`dStaticArray_t`** is a fixed-capacity array implementation that provides bounds-safe operations without automatic growth. Unlike dynamic arrays, static arrays have a predetermined maximum size set at creation.

### When to Use

- Fixed-size buffers (ring buffers, circular queues)
- Pre-allocated pools (object pools, particle systems)
- Stack-based collections
- Embedded systems (predictable memory)
- Performance-critical paths (no realloc overhead)
- Serializable data structures

### Structure Definition

```c
typedef struct {
    size_t capacity;      // Fixed maximum number of elements
    size_t count;         // Current number of active elements
    size_t element_size;  // Size of each element in bytes
    void* data;           // Pointer to fixed-size buffer
} dStaticArray_t;
```

> ⚠️ **Warning:** Never modify these fields directly. Always use the provided API functions.

---

## Quick Start

### Basic Lifecycle

```c
#include <Daedalus.h>

// 1. Create fixed-capacity array (max 10 integers)
dStaticArray_t* numbers = d_InitStaticArray(10, sizeof(int));

// 2. Add elements
int value = 42;
d_AppendDataToStaticArray(numbers, &value);

value = 99;
d_AppendDataToStaticArray(numbers, &value);

// 3. Access elements
int* first = (int*)d_IndexDataFromStaticArray(numbers, 0);
d_LogInfoF("First element: %d", *first);  // Output: 42

// 4. Check capacity
size_t free_space = d_GetFreeSpaceInStaticArray(numbers);
d_LogInfoF("Can add %zu more elements", free_space);  // Output: 8

// 5. Clean up
d_DestroyStaticArray(numbers);
```

### Quick Example: Ring Buffer

```c
#define BUFFER_SIZE 5

dStaticArray_t* ring_buffer = d_InitStaticArray(BUFFER_SIZE, sizeof(int));

// Fill buffer
for (int i = 0; i < BUFFER_SIZE; i++) {
    int val = i * 10;
    d_AppendDataToStaticArray(ring_buffer, &val);
}

// Buffer is now full
if (d_GetFreeSpaceInStaticArray(ring_buffer) == 0) {
    d_LogInfo("Buffer full!");

    // Pop oldest value
    int* oldest = (int*)d_PopDataFromStaticArray(ring_buffer);
    d_LogInfoF("Removed: %d", *oldest);

    // Can now add new value
    int new_val = 50;
    d_AppendDataToStaticArray(ring_buffer, &new_val);
}

d_DestroyStaticArray(ring_buffer);
```

---

## Core Operations

### Creating and Destroying

```c
// Create array with fixed capacity
dStaticArray_t* arr = d_InitStaticArray(20, sizeof(float));
if (arr == NULL) {
    d_LogError("Failed to allocate array");
    return -1;
}

// ... use array ...

// Clean up
d_DestroyStaticArray(arr);
```

**Creation Parameters:**
- `capacity`: Maximum number of elements (must be > 0)
- `element_size`: Size of each element in bytes (must be > 0)

**Important Notes:**
- Returns `NULL` on allocation failure
- Data buffer is zero-initialized for predictable behavior
- Capacity is fixed for the lifetime of the array
- `count` starts at 0, grows with appends

### Appending Elements

```c
dStaticArray_t* arr = d_InitStaticArray(5, sizeof(int));

// Append elements
for (int i = 0; i < 5; i++) {
    if (d_AppendDataToStaticArray(arr, &i) != 0) {
        d_LogInfoF("Failed to append element %d", i);
        break;
    }
}

// Try to append when full
int extra = 100;
if (d_AppendDataToStaticArray(arr, &extra) != 0) {
    d_LogInfo("Array is full! Cannot append");
}

d_DestroyStaticArray(arr);
```

**Append Behavior:**
- Returns `0` on success, `1` on failure
- Fails if array is at capacity (`count >= capacity`)
- Fails if array or data is `NULL`
- Copies `element_size` bytes from data pointer
- Increments `count` on successful append

**Performance:**
- Always O(1) - no reallocation
- Predictable memory footprint

### Accessing Elements

```c
dStaticArray_t* arr = d_InitStaticArray(5, sizeof(int));

// Add some values
for (int i = 0; i < 5; i++) {
    d_AppendDataToStaticArray(arr, &i);
}

// Access by index
dString_t* output = d_InitString();
for (size_t i = 0; i < arr->count; i++) {
    int* value = (int*)d_IndexDataFromStaticArray(arr, i);
    if (value != NULL) {
        d_AppendIntToString(output, *value);
        d_AppendToString(output, " ", 0);
    }
}
d_LogInfo(d_PeekString(output));  // Output: 0 1 2 3 4
d_DestroyString(output);

// Out of bounds access
int* invalid = (int*)d_IndexDataFromStaticArray(arr, 10);
if (invalid == NULL) {
    d_LogInfo("Index out of bounds");
}

d_DestroyStaticArray(arr);
```

**Access Behavior:**
- Returns pointer to element, or `NULL` if out of bounds
- Index must be `< count` (not `< capacity`)
- Pointer valid until array is destroyed
- Can modify element through returned pointer

**Modifying Elements:**
```c
int* element = (int*)d_IndexDataFromStaticArray(arr, 2);
if (element) {
    *element = 999;  // Modify in place
}
```

### Stack Operations (Pop)

```c
dStaticArray_t* stack = d_InitStaticArray(10, sizeof(int));

// Push values
for (int i = 1; i <= 5; i++) {
    d_AppendDataToStaticArray(stack, &i);
}

// Pop values (LIFO)
dString_t* popped = d_InitString();
while (stack->count > 0) {
    int* value = (int*)d_PopDataFromStaticArray(stack);
    d_AppendIntToString(popped, *value);
    d_AppendToString(popped, " ", 0);
}
d_LogInfo(d_PeekString(popped));  // Output: 5 4 3 2 1
d_DestroyString(popped);

d_DestroyStaticArray(stack);
```

**Pop Behavior:**
- Returns pointer to last element
- Decrements `count` (element marked inactive)
- Returns `NULL` if array is empty
- Returned pointer valid until next append
- Data remains in buffer but is no longer accessible

---

## Utility Functions

### Checking Free Space

```c
dStaticArray_t* arr = d_InitStaticArray(10, sizeof(int));

d_LogInfoF("Initial free space: %zu", d_GetFreeSpaceInStaticArray(arr));  // 10

// Add 3 elements
for (int i = 0; i < 3; i++) {
    d_AppendDataToStaticArray(arr, &i);
}

d_LogInfoF("Free space: %zu", d_GetFreeSpaceInStaticArray(arr));  // 7

// Check before appending
if (d_GetFreeSpaceInStaticArray(arr) > 0) {
    int val = 42;
    d_AppendDataToStaticArray(arr, &val);  // Safe to append
}

d_DestroyStaticArray(arr);
```

**Use Cases:**
- Pre-flight checks before batch operations
- Capacity management
- Buffer overflow prevention

### Filling Array

```c
dStaticArray_t* arr = d_InitStaticArray(10, sizeof(int));

// Fill first 5 positions with value 42
int value = 42;
d_FillDataInStaticArray(arr, &value, 5);

// Check result
dString_t* result = d_InitString();
for (size_t i = 0; i < arr->count; i++) {
    int* v = (int*)d_IndexDataFromStaticArray(arr, i);
    d_AppendIntToString(result, *v);
    d_AppendToString(result, " ", 0);
}
d_LogInfo(d_PeekString(result));  // Output: 42 42 42 42 42
d_DestroyString(result);

d_DestroyStaticArray(arr);
```

**Fill Behavior:**
- Copies value to N positions
- Sets `count` to `num_elements`
- Overwrites existing data
- Fails if `num_elements > capacity`
- Returns `0` on success, `1` on failure

**Common Uses:**
- Initialize buffers with default values
- Reset arrays to known state
- Create homogeneous collections

### Raw Memory Access

```c
dStaticArray_t* arr = d_InitStaticArray(5, sizeof(int));

// Add some data
for (int i = 0; i < 5; i++) {
    d_AppendDataToStaticArray(arr, &i);
}

// Get raw buffer pointer
void* raw_buffer = d_PeekRawMemoryOfStaticArray(arr);

// Direct memory operations (use with caution!)
int* raw_ints = (int*)raw_buffer;
dString_t* output = d_InitString();
for (size_t i = 0; i < arr->count; i++) {
    d_AppendIntToString(output, raw_ints[i]);
    d_AppendToString(output, " ", 0);
}
d_LogInfo(d_PeekString(output));  // Output: 0 1 2 3 4
d_DestroyString(output);

d_DestroyStaticArray(arr);
```

> ⚠️ **Warning:** Raw memory access bypasses safety checks. Use only for advanced operations, serialization, or interfacing with external libraries.

**Use Cases:**
- Binary serialization
- Interfacing with C APIs expecting raw buffers
- High-performance batch operations
- Memory dumps

---

## File Persistence

### Saving to File

```c
dStaticArray_t* config = d_InitStaticArray(10, sizeof(int));

// Populate with configuration data
int settings[] = {1920, 1080, 60, 1, 0, 100, 75, 50, 25, 10};
for (int i = 0; i < 10; i++) {
    d_AppendDataToStaticArray(config, &settings[i]);
}

// Save to binary file
if (d_SaveStaticArrayToFile("config.dat", config) == 0) {
    d_LogInfo("Configuration saved");
} else {
    d_LogError("Failed to save");
}

d_DestroyStaticArray(config);
```

**Binary File Format:**
- Magic number: `0xDAEDDDCA` (Daedalus Array)
- Version: `1` (uint32_t)
- Capacity: (size_t)
- Count: (size_t)
- Element size: (size_t)
- Data: raw bytes (capacity * element_size)

### Loading from File

```c
// Load saved array
dStaticArray_t* loaded = d_LoadStaticArrayFromFile("config.dat");

if (loaded == NULL) {
    d_LogError("Failed to load configuration");
    return -1;
}

d_LogInfoF("Loaded array: capacity=%zu, count=%zu, element_size=%zu",
           loaded->capacity, loaded->count, loaded->element_size);

// Verify data
dString_t* data = d_InitString();
for (size_t i = 0; i < loaded->count; i++) {
    int* val = (int*)d_IndexDataFromStaticArray(loaded, i);
    d_AppendIntToString(data, *val);
    d_AppendToString(data, " ", 0);
}
d_LogInfo(d_PeekString(data));
d_DestroyString(data);

d_DestroyStaticArray(loaded);
```

**Load Behavior:**
- Validates magic number and version
- Checks metadata consistency
- Allocates new array with original dimensions
- Returns `NULL` on any error

**Error Handling:**
- Invalid magic number → corrupted file
- Unsupported version → incompatible format
- Invalid metadata → malformed file
- Allocation failure → out of memory

---

## Iteration

### Basic Iteration

```c
// Callback function
void print_element(size_t index, const void* data, size_t size, void* user_data) {
    const int* value = (const int*)data;
    d_LogInfoF("Element %zu: %d", index, *value);
}

dStaticArray_t* arr = d_InitStaticArray(5, sizeof(int));

for (int i = 0; i < 5; i++) {
    d_AppendDataToStaticArray(arr, &i);
}

// Iterate with callback
d_IterateStaticArray(arr, print_element, NULL);
// Output:
// Element 0: 0
// Element 1: 1
// Element 2: 2
// Element 3: 3
// Element 4: 4

d_DestroyStaticArray(arr);
```

### Iteration with Context

```c
typedef struct {
    int sum;
    int max;
} Stats;

void calculate_stats(size_t index, const void* data, size_t size, void* user_data) {
    const int* value = (const int*)data;
    Stats* stats = (Stats*)user_data;

    stats->sum += *value;
    if (*value > stats->max) {
        stats->max = *value;
    }
}

dStaticArray_t* numbers = d_InitStaticArray(10, sizeof(int));

int values[] = {5, 12, 3, 18, 7, 22, 9, 15, 1, 11};
for (int i = 0; i < 10; i++) {
    d_AppendDataToStaticArray(numbers, &values[i]);
}

Stats stats = {0, 0};
d_IterateStaticArray(numbers, calculate_stats, &stats);

d_LogInfoF("Sum: %d, Max: %d", stats.sum, stats.max);
// Output: Sum: 103, Max: 22

d_DestroyStaticArray(numbers);
```

**Iterator Callback Signature:**
```c
typedef void (*dStaticArrayIteratorFunc)(
    size_t index,
    const void* data,
    size_t element_size,
    void* user_data
);
```

---

## Working with Different Types

### Storing Integers

```c
dStaticArray_t* ints = d_InitStaticArray(5, sizeof(int));

int values[] = {10, 20, 30, 40, 50};
for (int i = 0; i < 5; i++) {
    d_AppendDataToStaticArray(ints, &values[i]);
}

int* ptr = (int*)d_IndexDataFromStaticArray(ints, 2);
d_LogInfoF("Value: %d", *ptr);  // Output: 30

d_DestroyStaticArray(ints);
```

### Storing Floats

```c
dStaticArray_t* floats = d_InitStaticArray(3, sizeof(float));

float pi = 3.14159f;
float e = 2.71828f;
d_AppendDataToStaticArray(floats, &pi);
d_AppendDataToStaticArray(floats, &e);

float* val = (float*)d_IndexDataFromStaticArray(floats, 0);
d_LogInfoF("Pi: %.5f", *val);  // Output: 3.14159

d_DestroyStaticArray(floats);
```

### Storing Structs

```c
typedef struct {
    char name[32];
    int health;
    float x, y;
} Entity;

dStaticArray_t* entities = d_InitStaticArray(100, sizeof(Entity));

Entity player = {"Player", 100, 0.0f, 0.0f};
Entity enemy = {"Goblin", 50, 10.0f, 5.0f};

d_AppendDataToStaticArray(entities, &player);
d_AppendDataToStaticArray(entities, &enemy);

Entity* e = (Entity*)d_IndexDataFromStaticArray(entities, 0);
d_LogInfoF("%s at (%.1f, %.1f) with %d HP", e->name, e->x, e->y, e->health);
// Output: Player at (0.0, 0.0) with 100 HP

d_DestroyStaticArray(entities);
```

### Storing Pointers

```c
typedef struct {
    int id;
    char data[64];
} Record;

// Array of Record pointers
dStaticArray_t* record_ptrs = d_InitStaticArray(10, sizeof(Record*));

// Create records on heap
Record* r1 = malloc(sizeof(Record));
r1->id = 1;
strcpy(r1->data, "First");

Record* r2 = malloc(sizeof(Record));
r2->id = 2;
strcpy(r2->data, "Second");

// Store pointers
d_AppendDataToStaticArray(record_ptrs, &r1);
d_AppendDataToStaticArray(record_ptrs, &r2);

// Access
Record** ptr_to_ptr = (Record**)d_IndexDataFromStaticArray(record_ptrs, 0);
Record* actual_record = *ptr_to_ptr;
d_LogInfoF("Record %d: %s", actual_record->id, actual_record->data);

// IMPORTANT: Free records before destroying array
for (size_t i = 0; i < record_ptrs->count; i++) {
    Record** p = (Record**)d_IndexDataFromStaticArray(record_ptrs, i);
    free(*p);
}
d_DestroyStaticArray(record_ptrs);
```

---

## Advanced Patterns

### Object Pool

```c
typedef struct {
    int active;
    float x, y;
    float vx, vy;
} Particle;

typedef struct {
    dStaticArray_t* pool;
} ParticlePool;

ParticlePool* create_pool(size_t max_particles) {
    ParticlePool* p = malloc(sizeof(ParticlePool));
    p->pool = d_InitStaticArray(max_particles, sizeof(Particle));

    // Initialize all particles as inactive
    Particle inactive = {0, 0.0f, 0.0f, 0.0f, 0.0f};
    d_FillDataInStaticArray(p->pool, &inactive, max_particles);

    return p;
}

Particle* allocate_particle(ParticlePool* pool) {
    for (size_t i = 0; i < pool->pool->count; i++) {
        Particle* p = (Particle*)d_IndexDataFromStaticArray(pool->pool, i);
        if (!p->active) {
            p->active = 1;
            return p;
        }
    }
    return NULL;  // Pool exhausted
}

void free_particle(Particle* p) {
    p->active = 0;
}

void destroy_pool(ParticlePool* pool) {
    d_DestroyStaticArray(pool->pool);
    free(pool);
}
```

### Circular Buffer

```c
typedef struct {
    dStaticArray_t* buffer;
    size_t read_pos;
    size_t write_pos;
} CircularBuffer;

CircularBuffer* create_circular_buffer(size_t capacity, size_t element_size) {
    CircularBuffer* cb = malloc(sizeof(CircularBuffer));
    cb->buffer = d_InitStaticArray(capacity, element_size);
    cb->read_pos = 0;
    cb->write_pos = 0;
    return cb;
}

int cb_push(CircularBuffer* cb, void* data) {
    if ((cb->write_pos + 1) % cb->buffer->capacity == cb->read_pos) {
        return 1;  // Buffer full
    }

    // Manual write to specific position
    char* dest = (char*)cb->buffer->data + (cb->write_pos * cb->buffer->element_size);
    memcpy(dest, data, cb->buffer->element_size);

    cb->write_pos = (cb->write_pos + 1) % cb->buffer->capacity;
    return 0;
}

void* cb_pop(CircularBuffer* cb) {
    if (cb->read_pos == cb->write_pos) {
        return NULL;  // Buffer empty
    }

    void* data = (char*)cb->buffer->data + (cb->read_pos * cb->buffer->element_size);
    cb->read_pos = (cb->read_pos + 1) % cb->buffer->capacity;
    return data;
}

void destroy_circular_buffer(CircularBuffer* cb) {
    d_DestroyStaticArray(cb->buffer);
    free(cb);
}
```

### Fixed-Size Cache

```c
#define CACHE_SIZE 100

typedef struct {
    int key;
    void* value;
} CacheEntry;

dStaticArray_t* create_cache() {
    dStaticArray_t* cache = d_InitStaticArray(CACHE_SIZE, sizeof(CacheEntry));

    // Initialize with invalid keys
    CacheEntry empty = {-1, NULL};
    d_FillDataInStaticArray(cache, &empty, CACHE_SIZE);

    return cache;
}

void cache_put(dStaticArray_t* cache, int key, void* value) {
    size_t index = key % CACHE_SIZE;
    CacheEntry* entry = (CacheEntry*)d_IndexDataFromStaticArray(cache, index);
    entry->key = key;
    entry->value = value;
}

void* cache_get(dStaticArray_t* cache, int key) {
    size_t index = key % CACHE_SIZE;
    CacheEntry* entry = (CacheEntry*)d_IndexDataFromStaticArray(cache, index);

    if (entry->key == key) {
        return entry->value;
    }
    return NULL;  // Cache miss
}
```

---

## Complete API Reference

### Core Functions

| Function | Purpose | Returns |
|----------|---------|---------|
| `d_InitStaticArray(capacity, element_size)` | Create new array | `dStaticArray_t*` or `NULL` |
| `d_DestroyStaticArray(array)` | Free all memory | `0` on success, `1` on failure |

### Element Access

| Function | Purpose | Returns |
|----------|---------|---------|
| `d_AppendDataToStaticArray(array, data)` | Add element to end | `0` on success, `1` on failure |
| `d_IndexDataFromStaticArray(array, index)` | Get pointer to element | `void*` or `NULL` |
| `d_PopDataFromStaticArray(array)` | Remove and return last element | `void*` or `NULL` |

### Utility Functions

| Function | Purpose | Returns |
|----------|---------|---------|
| `d_GetFreeSpaceInStaticArray(array)` | Get remaining capacity | `size_t` (slots available) |
| `d_FillDataInStaticArray(array, value, num)` | Fill with value | `0` on success, `1` on failure |
| `d_PeekRawMemoryOfStaticArray(array)` | Get raw buffer pointer | `void*` or `NULL` |

### Persistence

| Function | Purpose | Returns |
|----------|---------|---------|
| `d_SaveStaticArrayToFile(filename, array)` | Save to binary file | `0` on success, `1` on failure |
| `d_LoadStaticArrayFromFile(filename)` | Load from binary file | `dStaticArray_t*` or `NULL` |

### Iteration

| Function | Purpose | Returns |
|----------|---------|---------|
| `d_IterateStaticArray(array, callback, data)` | Iterate with callback | `0` on success, `1` on failure |

---

## Best Practices

### ✅ Pre-allocate Sufficient Capacity

```c
// GOOD: Allocate for known maximum
#define MAX_PLAYERS 64
dStaticArray_t* players = d_InitStaticArray(MAX_PLAYERS, sizeof(Player));

// AVOID: Undersized arrays lead to append failures
dStaticArray_t* bad = d_InitStaticArray(2, sizeof(Player));  // Too small!
```

### ✅ Check Free Space Before Bulk Operations

```c
// GOOD: Pre-flight check
if (d_GetFreeSpaceInStaticArray(arr) >= batch_size) {
    for (size_t i = 0; i < batch_size; i++) {
        d_AppendDataToStaticArray(arr, &data[i]);
    }
} else {
    d_LogInfo("Insufficient space for batch operation");
}

// AVOID: Failing mid-operation
for (size_t i = 0; i < batch_size; i++) {
    if (d_AppendDataToStaticArray(arr, &data[i]) != 0) {
        d_LogInfo("Failed partway through!");  // Partial state
        break;
    }
}
```

### ✅ Use for Predictable Memory

```c
// GOOD: Embedded/real-time systems
dStaticArray_t* sensor_buffer = d_InitStaticArray(1000, sizeof(SensorReading));
// Fixed 1000 * sizeof(SensorReading) bytes, no surprises

// AVOID: Dynamic arrays in real-time code
dArray_t* unpredictable = d_InitArray(10, sizeof(SensorReading));
// May reallocate at unpredictable times!
```

### ✅ Bounds Checking

```c
// GOOD: Check before access
if (index < arr->count) {
    void* data = d_IndexDataFromStaticArray(arr, index);
    // Use data
}

// GOOD: NULL check after access
void* data = d_IndexDataFromStaticArray(arr, index);
if (data != NULL) {
    // Safe to use
}

// AVOID: Unchecked access
void* data = d_IndexDataFromStaticArray(arr, index);
int value = *(int*)data;  // May crash if NULL!
```

### ✅ Fill for Initialization

```c
// GOOD: Initialize to known state
Entity default_entity = {0, "None", 0, 0.0f, 0.0f};
d_FillDataInStaticArray(entities, &default_entity, entities->capacity);

// Now all slots are initialized
for (size_t i = 0; i < entities->capacity; i++) {
    Entity* e = (Entity*)d_IndexDataFromStaticArray(entities, i);
    // e is always valid, never uninitialized
}
```

### ✅ File Persistence

```c
// GOOD: Version your file format
// If you change the struct, save a new version number
// Check version on load to handle migrations

// GOOD: Validate loaded data
dStaticArray_t* loaded = d_LoadStaticArrayFromFile("data.bin");
if (loaded == NULL) {
    d_LogInfo("Load failed, using defaults");
    loaded = d_InitStaticArray(DEFAULT_SIZE, sizeof(Data));
}

// AVOID: Trusting file data blindly
dStaticArray_t* unsafe = d_LoadStaticArrayFromFile("untrusted.bin");
// What if file is corrupted or malicious?
```

### ⚠️ Common Pitfalls

**DON'T exceed capacity:**
```c
// WRONG ❌ - No check, will fail
for (int i = 0; i < 1000; i++) {
    d_AppendDataToStaticArray(small_array, &i);  // Fails after capacity!
}

// RIGHT ✅ - Check capacity
size_t max = small_array->capacity;
for (size_t i = 0; i < max && i < 1000; i++) {
    d_AppendDataToStaticArray(small_array, &i);
}
```

**DON'T forget to free heap-allocated elements:**
```c
// WRONG ❌ - Memory leak
dStaticArray_t* ptrs = d_InitStaticArray(10, sizeof(Data*));
for (int i = 0; i < 10; i++) {
    Data* d = malloc(sizeof(Data));
    d_AppendDataToStaticArray(ptrs, &d);
}
d_DestroyStaticArray(ptrs);  // Leaks all Data* allocations!

// RIGHT ✅ - Free first
for (size_t i = 0; i < ptrs->count; i++) {
    Data** p = (Data**)d_IndexDataFromStaticArray(ptrs, i);
    free(*p);
}
d_DestroyStaticArray(ptrs);
```

**DON'T use capacity for iteration:**
```c
// WRONG ❌ - May access uninitialized data
for (size_t i = 0; i < arr->capacity; i++) {
    void* data = d_IndexDataFromStaticArray(arr, i);  // Returns NULL when i >= count
}

// RIGHT ✅ - Use count
for (size_t i = 0; i < arr->count; i++) {
    void* data = d_IndexDataFromStaticArray(arr, i);  // Always valid
}
```

---

## Quick Reference Card

| Task | Code |
|------|------|
| **Create** | `d_InitStaticArray(capacity, sizeof(Type))` |
| **Destroy** | `d_DestroyStaticArray(arr)` |
| **Append** | `d_AppendDataToStaticArray(arr, &value)` |
| **Access** | `(Type*)d_IndexDataFromStaticArray(arr, i)` |
| **Pop** | `(Type*)d_PopDataFromStaticArray(arr)` |
| **Free space** | `d_GetFreeSpaceInStaticArray(arr)` |
| **Fill** | `d_FillDataInStaticArray(arr, &val, n)` |
| **Raw buffer** | `d_PeekRawMemoryOfStaticArray(arr)` |
| **Save** | `d_SaveStaticArrayToFile(file, arr)` |
| **Load** | `d_LoadStaticArrayFromFile(file)` |
| **Iterate** | `d_IterateStaticArray(arr, callback, data)` |
| **Count** | `arr->count` |
| **Capacity** | `arr->capacity` |

---

## Comparison: Static vs Dynamic Arrays

| Feature | Static Array | Dynamic Array |
|---------|--------------|---------------|
| **Capacity** | Fixed at creation | Grows automatically |
| **Reallocation** | Never | When capacity exceeded |
| **Memory** | Predictable | May grow unexpectedly |
| **Performance** | O(1) always | O(1) amortized |
| **Use Case** | Fixed buffers, pools | Unknown size collections |
| **Overhead** | None | Realloc overhead |
| **Append when full** | Fails | Grows array |

**Choose Static When:**
- Maximum size is known
- Predictable memory is critical
- Real-time/embedded systems
- No reallocation overhead desired

**Choose Dynamic When:**
- Size unknown at creation
- Need automatic growth
- Convenience over control
- Memory availability not critical

---

**🏗️ Part of the Daedalus Library**
*Master-crafted tools for the MIDAS Toolchain*

For more documentation, see:
- [Dynamic Strings](Usage-Strings.md)
- [Dynamic Arrays](Usage-Arrays.md)
- [Dynamic Hash Tables](Usage-Tables.md)
- [Logging System](Usage-Logging.md)
