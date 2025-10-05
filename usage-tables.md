# Dynamic Hash Tables (`dTable_t`) - Usage Guide

## Table of Contents
- [Overview](#overview)
- [Quick Start](#quick-start)
- [Core Operations](#core-operations)
- [Advanced Features](#advanced-features)
- [Built-in Hash & Compare Functions](#built-in-hash--compare-functions)
- [Custom Hash & Compare Functions](#custom-hash--compare-functions)
- [Complete API Reference](#complete-api-reference)
- [Best Practices](#best-practices)

---

## Overview

**`dTable_t`** is a dynamic hash table implementation that provides O(1) average-case lookups, insertions, and deletions with automatic growth and rehashing.

### When to Use

- Dictionary/map data structures
- Caching and memoization
- Entity lookup by ID
- Configuration settings
- Symbol tables
- Any key-value association

### Structure Definition

```c
typedef struct {
    dArray_t* buckets;                  // Array of linked list buckets
    size_t num_buckets;                 // Current bucket count
    size_t count;                       // Number of entries
    size_t key_size;                    // Size of keys in bytes
    size_t value_size;                  // Size of values in bytes
    dTableHashFunc hash_func;           // Hash function pointer
    dTableCompareFunc compare_func;     // Compare function pointer
    float load_factor_threshold;        // Rehash trigger (default 0.75)
} dTable_t;
```

> ⚠️ **Warning:** Never modify these fields directly. Always use the provided API functions.

---

## Quick Start

### Basic Lifecycle

```c
#include <Daedalus.h>

// 1. Create hash table
//    - key_size: sizeof(int)
//    - value_size: sizeof(char*)
//    - hash_func: d_HashInt (built-in)
//    - compare_func: d_CompareInt (built-in)
//    - initial_buckets: 16
dTable_t* table = d_InitTable(sizeof(int), sizeof(char*),
                               d_HashInt, d_CompareInt, 16);

// 2. Insert key-value pairs
int key1 = 42;
char* value1 = "Hello";
d_SetDataInTable(table, &key1, &value1);

int key2 = 99;
char* value2 = "World";
d_SetDataInTable(table, &key2, &value2);

// 3. Retrieve values
char** result = (char**)d_GetDataFromTable(table, &key1);
if (result != NULL) {
    printf("Found: %s\n", *result);  // Output: Hello
}

// 4. Clean up
d_DestroyTable(&table);  // table is now NULL
```

### Quick Example: Player Scores

```c
// Create scoreboard
dTable_t* scores = d_InitTable(sizeof(char*), sizeof(int),
                                d_HashString, d_CompareString, 16);

// Add players
char* alice = "Alice";
int score_alice = 1500;
d_SetDataInTable(scores, &alice, &score_alice);

char* bob = "Bob";
int score_bob = 1200;
d_SetDataInTable(scores, &bob, &score_bob);

// Lookup score
char* lookup = "Alice";
int* score = (int*)d_GetDataFromTable(scores, &lookup);
printf("%s: %d points\n", lookup, *score);  // Alice: 1500 points

// Update score
score_alice = 1600;
d_SetDataInTable(scores, &alice, &score_alice);

d_DestroyTable(&scores);
```

---

## Core Operations

### Creating and Destroying

```c
// Create with custom parameters
dTable_t* table = d_InitTable(
    sizeof(int),        // Key size
    sizeof(float),      // Value size
    d_HashInt,         // Hash function
    d_CompareInt,      // Compare function
    32                 // Initial number of buckets
);

if (table == NULL) {
    fprintf(stderr, "Failed to create table\n");
    return -1;
}

// ... use table ...

// Clean up (sets pointer to NULL)
d_DestroyTable(&table);
// table is now NULL
```

**Creation Parameters:**
- `key_size`: Size of keys in bytes (must be > 0)
- `value_size`: Size of values in bytes (must be > 0)
- `hash_func`: Function to hash keys
- `compare_func`: Function to compare keys
- `initial_num_buckets`: Starting bucket count (must be > 0)

**Important Notes:**
- Returns `NULL` on allocation failure
- `d_DestroyTable` takes `dTable_t**` and nullifies the pointer
- All memory (keys, values, buckets) is freed on destroy

### Inserting/Updating (Upsert)

```c
dTable_t* table = d_InitTable(sizeof(int), sizeof(char*),
                               d_HashInt, d_CompareInt, 16);

// Insert new key-value pair
int key = 42;
char* value = "initial";
d_SetDataInTable(table, &key, &value);

// Update existing key (upsert behavior)
value = "updated";
d_SetDataInTable(table, &key, &value);  // Replaces "initial"

// Check result
char** result = (char**)d_GetDataFromTable(table, &key);
printf("Value: %s\n", *result);  // Output: updated

d_DestroyTable(&table);
```

**Upsert Behavior:**
- If key exists: replaces value
- If key doesn't exist: creates new entry
- Copies key and value data (doesn't store pointers)
- Triggers automatic rehash if load factor exceeded
- Returns `0` on success, `1` on failure

**Performance:**
- Average case: O(1)
- Worst case: O(n) during rehash
- Amortized O(1) with good hash function

### Retrieving Values

```c
dTable_t* inventory = d_InitTable(sizeof(char*), sizeof(int),
                                   d_HashString, d_CompareString, 16);

// Add items
char* sword = "Sword";
int sword_count = 3;
d_SetDataInTable(inventory, &sword, &sword_count);

char* potion = "Potion";
int potion_count = 10;
d_SetDataInTable(inventory, &potion, &potion_count);

// Retrieve item count
char* lookup = "Sword";
int* count = (int*)d_GetDataFromTable(inventory, &lookup);
if (count != NULL) {
    printf("Swords: %d\n", *count);  // Output: Swords: 3
}

// Non-existent item
lookup = "Shield";
count = (int*)d_GetDataFromTable(inventory, &lookup);
if (count == NULL) {
    printf("Item not found\n");
}

d_DestroyTable(&inventory);
```

**Get Behavior:**
- Returns pointer to internal value data
- Returns `NULL` if key not found
- Pointer valid until table is modified or destroyed
- Average case: O(1)

**Modifying Retrieved Values:**
```c
// You can modify values in place
int* value = (int*)d_GetDataFromTable(table, &key);
if (value) {
    *value += 10;  // Direct modification
}
```

> ⚠️ **Warning:** Pointer becomes invalid after table modifications (insert/remove/rehash).

### Removing Entries

```c
dTable_t* table = d_InitTable(sizeof(int), sizeof(char*),
                               d_HashInt, d_CompareInt, 16);

// Add entry
int key = 42;
char* value = "test";
d_SetDataInTable(table, &key, &value);
printf("Count: %zu\n", d_GetCountInTable(table));  // 1

// Remove the entry
int result = d_RemoveDataFromTable(table, &key);
if (result == 0) {
    printf("Removed successfully\n");
}
printf("Count: %zu\n", d_GetCountInTable(table));  // 0

// Try to remove non-existent key
result = d_RemoveDataFromTable(table, &key);
if (result == 1) {
    printf("Key not found\n");
}

d_DestroyTable(&table);
```

**Remove Behavior:**
- Frees key and value memory
- Returns `0` on success, `1` if key not found
- Does NOT trigger rehashing
- Average case: O(1)

### Checking Key Existence

```c
int key = 42;

if (d_CheckForKeyInTable(table, &key) == 0) {
    printf("Key exists\n");
} else {
    printf("Key not found\n");
}
```

**Returns:**
- `0` if key exists
- `1` if key not found or error

**Use Case:** Check before insert/update to avoid overwrites.

### Getting Entry Count

```c
size_t count = d_GetCountInTable(table);
printf("Table has %zu entries\n", count);

// Check if empty
if (d_GetCountInTable(table) == 0) {
    printf("Table is empty\n");
}
```

Returns current number of key-value pairs.

### Clearing Table

```c
// Add some entries
for (int i = 0; i < 100; i++) {
    d_SetDataInTable(table, &i, &i);
}
printf("Before clear: %zu entries\n", d_GetCountInTable(table));  // 100

// Remove all entries but keep structure
d_ClearTable(table);
printf("After clear: %zu entries\n", d_GetCountInTable(table));  // 0

// Table is empty but still usable
int new_key = 5;
d_SetDataInTable(table, &new_key, &new_key);  // Works fine
```

**Clear vs Destroy:**
- `d_ClearTable`: Empties table, preserves structure, reusable
- `d_DestroyTable`: Frees everything, pointer becomes NULL

**When to Use:**
- Resetting table state between operations
- Reusing table with different data
- Memory optimization (keeps buckets allocated)

---

## Advanced Features

### Automatic Rehashing

```c
dTable_t* table = d_InitTable(sizeof(int), sizeof(int),
                               d_HashInt, d_CompareInt, 4);

printf("Initial buckets: %zu\n", table->num_buckets);  // 4

// Load factor threshold: 0.75 (default)
// Triggers when: count / num_buckets > 0.75

// Add 3 elements → no rehash (3/4 = 0.75, at threshold)
for (int i = 0; i < 3; i++) {
    d_SetDataInTable(table, &i, &i);
}
printf("After 3 inserts: %zu buckets\n", table->num_buckets);  // 4

// Add 4th element → triggers rehash (4/4 = 1.0 > 0.75)
int key = 3;
d_SetDataInTable(table, &key, &key);
printf("After 4th insert: %zu buckets\n", table->num_buckets);  // 8 (doubled)

// Add more → triggers another rehash at 7 entries
for (int i = 4; i < 7; i++) {
    d_SetDataInTable(table, &i, &i);
}
printf("After 7 inserts: %zu buckets\n", table->num_buckets);  // 16 (doubled again)

d_DestroyTable(&table);
```

**How It Works:**
1. After each insert, checks: `count / num_buckets > 0.75`
2. If exceeded, doubles bucket count
3. Redistributes all entries to new buckets
4. Maintains O(1) average performance

**Load Factor Threshold:**
- Default: `0.75` (75% full)
- Higher values: denser table, more collisions
- Lower values: sparser table, more memory
- Field: `table->load_factor_threshold` (read-only, use API)

### Manual Rehashing

```c
dTable_t* table = d_InitTable(sizeof(int), sizeof(int),
                               d_HashInt, d_CompareInt, 16);

// Add many entries...
for (int i = 0; i < 100; i++) {
    d_SetDataInTable(table, &i, &i);
}

printf("Current buckets: %zu\n", table->num_buckets);

// Manual rehash to specific size
d_RehashTable(table, 128);
printf("After rehash: %zu buckets\n", table->num_buckets);  // 128

// Auto-resize (double current bucket count)
d_RehashTable(table, 0);
printf("After auto-resize: %zu buckets\n", table->num_buckets);  // 256

d_DestroyTable(&table);
```

**Rehash Function:**
```c
int d_RehashTable(dTable_t* table, size_t new_num_buckets);
```

**Parameters:**
- `new_num_buckets`: Target bucket count
  - `0`: Auto-double current count
  - `> 0`: Specific bucket count (must be larger than current)

**Behavior:**
- Returns `0` on success, `1` on failure
- Fails if `new_num_buckets <= current buckets`
- All entries preserved and redistributed
- Invalidates pointers from `d_GetDataFromTable`

**When to Use:**
- Pre-optimization when final size is known
- Performance tuning for specific workloads
- Reducing collisions after bulk operations

### Getting All Keys

```c
dTable_t* table = d_InitTable(sizeof(int), sizeof(char*),
                               d_HashInt, d_CompareInt, 16);

// Add entries
int keys[] = {10, 20, 30, 40};
char* values[] = {"ten", "twenty", "thirty", "forty"};
for (int i = 0; i < 4; i++) {
    d_SetDataInTable(table, &keys[i], &values[i]);
}

// Get all keys as array
dArray_t* all_keys = d_GetAllKeysFromTable(table);

printf("All keys: ");
for (size_t i = 0; i < all_keys->count; i++) {
    int* key = (int*)d_IndexDataFromArray(all_keys, i);
    printf("%d ", *key);
}
printf("\n");

// IMPORTANT: Destroy the array!
d_DestroyArray(all_keys);
d_DestroyTable(&table);
```

**Function:**
```c
dArray_t* d_GetAllKeysFromTable(const dTable_t* table);
```

**Behavior:**
- Returns newly allocated `dArray_t*` with copied keys
- Returns empty array (not NULL) if table is empty
- Caller must destroy array with `d_DestroyArray`
- Order is undefined (hash table iteration order)

**Use Cases:**
- Iterating all entries
- Exporting table contents
- Batch operations on all keys

### Getting All Values

```c
dArray_t* all_values = d_GetAllValuesFromTable(table);

printf("All values: ");
for (size_t i = 0; i < all_values->count; i++) {
    char** val = (char**)d_IndexDataFromArray(all_values, i);
    printf("%s ", *val);
}
printf("\n");

d_DestroyArray(all_values);
```

Same behavior as `d_GetAllKeysFromTable` but returns values.

### Iterating Key-Value Pairs

```c
// Get keys and values together
dArray_t* keys = d_GetAllKeysFromTable(table);
dArray_t* values = d_GetAllValuesFromTable(table);

for (size_t i = 0; i < keys->count; i++) {
    int* key = (int*)d_IndexDataFromArray(keys, i);
    char** val = (char**)d_IndexDataFromArray(values, i);
    printf("%d → %s\n", *key, *val);
}

d_DestroyArray(keys);
d_DestroyArray(values);
```

> ⚠️ **Note:** Order may differ between keys and values arrays. Use keys to look up corresponding values:

```c
dArray_t* keys = d_GetAllKeysFromTable(table);
for (size_t i = 0; i < keys->count; i++) {
    void* key = d_IndexDataFromArray(keys, i);
    void* val = d_GetDataFromTable(table, key);
    // Process key-value pair
}
d_DestroyArray(keys);
```

---

## Built-in Hash & Compare Functions

### Integer Hash/Compare

```c
dTable_t* table = d_InitTable(sizeof(int), sizeof(char*),
                               d_HashInt, d_CompareInt, 16);

int key = 42;
char* value = "answer";
d_SetDataInTable(table, &key, &value);

d_DestroyTable(&table);
```

**Functions:**
- `size_t d_HashInt(const void* key, size_t key_size)`
- `int d_CompareInt(const void* key1, const void* key2, size_t key_size)`

**Implementation:** FNV-1a hash algorithm

### String Hash/Compare

```c
dTable_t* dict = d_InitTable(sizeof(char*), sizeof(int),
                              d_HashString, d_CompareString, 16);

char* word = "hello";
int definition = 123;
d_SetDataInTable(dict, &word, &definition);

d_DestroyTable(&dict);
```

**Functions:**
- `size_t d_HashString(const void* key, size_t key_size)`
- `int d_CompareString(const void* key1, const void* key2, size_t key_size)`

**Important:**
- Keys are `char**` (pointer to string pointer)
- Uses `strcmp()` for comparison
- Null-terminated strings only

**Pattern:**
```c
char* key = "mykey";
d_SetDataInTable(table, &key, &value);  // Pass &key (address of pointer)

char* lookup = "mykey";
void* result = d_GetDataFromTable(table, &lookup);  // Pass &lookup
```

### String Literal Hash/Compare

```c
dTable_t* table = d_InitTable(sizeof(char*), sizeof(int),
                               d_HashStringLiteral, d_CompareStringLiteral, 16);
```

**Functions:**
- `size_t d_HashStringLiteral(const void* key, size_t key_size)`
- `int d_CompareStringLiteral(const void* key1, const void* key2, size_t key_size)`

**Use Case:** When passing string data directly instead of pointer-to-pointer.

### Float Hash/Compare

```c
dTable_t* table = d_InitTable(sizeof(float), sizeof(char*),
                               d_HashFloat, d_CompareFloat, 16);

float key = 3.14f;
char* value = "pi";
d_SetDataInTable(table, &key, &value);

d_DestroyTable(&table);
```

**Functions:**
- `size_t d_HashFloat(const void* key, size_t key_size)`
- `int d_CompareFloat(const void* key1, const void* key2, size_t key_size)`

**Implementation:** Binary representation hash/compare

> ⚠️ **Warning:** Floating-point keys may have precision issues. Use with caution.

### Binary Hash/Compare (Generic)

```c
typedef struct {
    int x, y;
} Point;

dTable_t* points = d_InitTable(sizeof(Point), sizeof(int),
                                d_HashBinary, d_CompareBinary, 16);

Point p = {10, 20};
int id = 1;
d_SetDataInTable(points, &p, &id);

d_DestroyTable(&points);
```

**Functions:**
- `size_t d_HashBinary(const void* key, size_t key_size)`
- `int d_CompareBinary(const void* key1, const void* key2, size_t key_size)`

**Implementation:**
- Hash: FNV-1a on raw bytes
- Compare: `memcmp()` on raw bytes

**Use Case:** Any fixed-size struct or data type.

### Case-Insensitive String Hash/Compare

```c
dTable_t* table = d_InitTable(sizeof(char*), sizeof(int),
                               d_HashStringCaseInsensitive,
                               d_CompareStringCaseInsensitive, 16);

char* key1 = "Hello";
int val = 42;
d_SetDataInTable(table, &key1, &val);

// Retrieves same value (case-insensitive)
char* key2 = "HELLO";
int* result = (int*)d_GetDataFromTable(table, &key2);
printf("Value: %d\n", *result);  // Output: 42

d_DestroyTable(&table);
```

**Functions:**
- `size_t d_HashStringCaseInsensitive(const void* key, size_t key_size)`
- `int d_CompareStringCaseInsensitive(const void* key1, const void* key2, size_t key_size)`

**Implementation:**
- Hash: Converts to lowercase before hashing
- Compare: `strcasecmp()`

---

## Custom Hash & Compare Functions

### Hash Function Signature

```c
typedef size_t (*dTableHashFunc)(const void* key, size_t key_size);
```

**Requirements:**
- Takes key data pointer and size
- Returns `size_t` hash value
- Deterministic: same key always produces same hash
- Should distribute values evenly across range

### Compare Function Signature

```c
typedef int (*dTableCompareFunc)(const void* key1, const void* key2, size_t key_size);
```

**Requirements:**
- Returns `0` if keys are equal
- Returns non-zero if keys are different
- Must be consistent with hash function
- Transitive: if A==B and B==C, then A==C

### Example: Custom Point Type

```c
typedef struct {
    int x, y;
} Point;

// Hash function using FNV-1a
size_t hash_point(const void* key, size_t key_size) {
    const Point* p = (const Point*)key;

    size_t hash = 2166136261u;  // FNV offset basis

    // Hash x coordinate
    hash ^= (size_t)p->x;
    hash *= 16777619u;  // FNV prime

    // Hash y coordinate
    hash ^= (size_t)p->y;
    hash *= 16777619u;

    return hash;
}

// Compare function
int compare_point(const void* key1, const void* key2, size_t key_size) {
    const Point* p1 = (const Point*)key1;
    const Point* p2 = (const Point*)key2;

    if (p1->x != p2->x) return 1;
    if (p1->y != p2->y) return 1;
    return 0;
}

// Usage
dTable_t* table = d_InitTable(sizeof(Point), sizeof(char*),
                               hash_point, compare_point, 16);

Point origin = {0, 0};
char* name = "origin";
d_SetDataInTable(table, &origin, &name);

Point lookup = {0, 0};
char** result = (char**)d_GetDataFromTable(table, &lookup);
printf("Point name: %s\n", *result);  // Output: origin

d_DestroyTable(&table);
```

### FNV-1a Hash Template

```c
size_t my_custom_hash(const void* key, size_t key_size) {
    const uint8_t* data = (const uint8_t*)key;
    size_t hash = 2166136261u;  // FNV offset basis

    for (size_t i = 0; i < key_size; i++) {
        hash ^= data[i];
        hash *= 16777619u;  // FNV prime
    }

    return hash;
}
```

**FNV-1a Properties:**
- Fast computation
- Good distribution
- Simple implementation
- Industry standard

### Example: String Hash with Length Limit

```c
size_t hash_string_limited(const void* key, size_t key_size) {
    const char** str_ptr = (const char**)key;
    const char* str = *str_ptr;

    size_t hash = 2166136261u;
    size_t max_len = 256;  // Limit hash computation

    for (size_t i = 0; str[i] != '\0' && i < max_len; i++) {
        hash ^= (uint8_t)str[i];
        hash *= 16777619u;
    }

    return hash;
}
```

---

## Complete API Reference

### Core Functions

| Function | Purpose | Returns |
|----------|---------|---------|
| `d_InitTable(key_size, value_size, hash, cmp, buckets)` | Create new table | `dTable_t*` or `NULL` |
| `d_DestroyTable(&table)` | Free all memory | `0` on success, `1` on failure |

### Data Operations

| Function | Purpose | Returns |
|----------|---------|---------|
| `d_SetDataInTable(table, key, value)` | Insert or update entry | `0` on success, `1` on failure |
| `d_GetDataFromTable(table, key)` | Retrieve value pointer | `void*` or `NULL` |
| `d_RemoveDataFromTable(table, key)` | Remove entry | `0` on success, `1` on failure |
| `d_CheckForKeyInTable(table, key)` | Check key existence | `0` if exists, `1` if not |

### Utility Functions

| Function | Purpose | Returns |
|----------|---------|---------|
| `d_GetCountInTable(table)` | Get number of entries | `size_t` |
| `d_ClearTable(table)` | Remove all entries | `0` on success, `1` on failure |
| `d_RehashTable(table, new_buckets)` | Resize bucket array | `0` on success, `1` on failure |
| `d_GetAllKeysFromTable(table)` | Get array of all keys | `dArray_t*` or `NULL` |
| `d_GetAllValuesFromTable(table)` | Get array of all values | `dArray_t*` or `NULL` |

### Built-in Hash Functions

| Type | Hash Function | Compare Function |
|------|---------------|------------------|
| Integer | `d_HashInt` | `d_CompareInt` |
| String (char**) | `d_HashString` | `d_CompareString` |
| String Literal (char*) | `d_HashStringLiteral` | `d_CompareStringLiteral` |
| Float | `d_HashFloat` | `d_CompareFloat` |
| Binary (generic) | `d_HashBinary` | `d_CompareBinary` |
| Case-insensitive string | `d_HashStringCaseInsensitive` | `d_CompareStringCaseInsensitive` |

---

## Best Practices

### ✅ Bucket Sizing

```c
// GOOD: Reasonable initial size for expected data
size_t expected_entries = 100;
size_t buckets = 128;  // Next power of 2 above expected
dTable_t* table = d_InitTable(..., buckets);

// AVOID: Too small for large datasets
dTable_t* bad = d_InitTable(..., 2);  // Will rehash many times!

// GOOD: Pre-size for known large data
dTable_t* big = d_InitTable(..., 1024);
```

**Guidelines:**
- Small tables (< 50 entries): 16-32 buckets
- Medium tables (50-500): 64-128 buckets
- Large tables (500-5000): 256-1024 buckets
- Very large (5000+): 2048+ buckets
- Powers of 2 not required but often optimal

### ✅ Hash Function Quality

```c
// GOOD: Use built-in functions
dTable_t* good = d_InitTable(sizeof(int), sizeof(int),
                              d_HashInt, d_CompareInt, 16);

// GOOD: Custom types use FNV-1a
size_t my_hash(const void* key, size_t key_size) {
    const uint8_t* data = (const uint8_t*)key;
    size_t hash = 2166136261u;
    for (size_t i = 0; i < key_size; i++) {
        hash ^= data[i];
        hash *= 16777619u;
    }
    return hash;
}

// AVOID: Poor distribution
size_t bad_hash(const void* key, size_t key_size) {
    return *(int*)key % 100;  // Terrible distribution!
}
```

**Good Hash Properties:**
- Uniform distribution across hash space
- Fast to compute
- Deterministic (same input = same output)
- Avalanche effect (small input change = large hash change)

### ✅ Pointer Lifetime Management

```c
// GOOD: Re-get pointers after modifications
int* val = (int*)d_GetDataFromTable(table, &key);
int x = *val;  // Safe - copy value

d_SetDataInTable(table, &other_key, &other_val);  // May rehash!

// val is now potentially invalid!
val = (int*)d_GetDataFromTable(table, &key);  // Get fresh pointer
int y = *val;  // Safe

// AVOID: Holding pointers across modifications
int* ptr = (int*)d_GetDataFromTable(table, &key);
d_SetDataInTable(table, &new_key, &new_val);  // Rehash may occur!
*ptr = 42;  // DANGER: Undefined behavior if rehashed
```

**Safe Pattern:**
1. Get pointer
2. Use immediately (read/write)
3. Don't hold across any table modifications

### ✅ String Keys

```c
// GOOD: Understand pointer level
dTable_t* dict = d_InitTable(sizeof(char*), sizeof(int),
                              d_HashString, d_CompareString, 16);

char* word = "hello";
int def = 123;
d_SetDataInTable(dict, &word, &def);  // Pass &word (char**)

// GOOD: Consistent lookups
char* lookup = "hello";
int* result = (int*)d_GetDataFromTable(dict, &lookup);  // Pass &lookup

// AVOID: Wrong pointer level
d_SetDataInTable(dict, word, &def);  // WRONG: word is char*, need char**
```

**String Key Checklist:**
- Key size: `sizeof(char*)` not `sizeof(char)`
- Pass address: `&string_var` not `string_var`
- Use `d_HashString` and `d_CompareString`

### ✅ Memory Management

```c
// GOOD: Always destroy tables
dTable_t* table = d_InitTable(...);
// ... use table ...
d_DestroyTable(&table);
// table is now NULL

// GOOD: Destroy arrays from GetAll functions
dArray_t* keys = d_GetAllKeysFromTable(table);
// ... use keys ...
d_DestroyArray(keys);

// AVOID: Memory leak
dArray_t* keys = d_GetAllKeysFromTable(table);
// ... use keys ...
// LEAK! Forgot to destroy array
```

### ✅ Error Handling

```c
// GOOD: Check for NULL on creation
dTable_t* table = d_InitTable(...);
if (table == NULL) {
    fprintf(stderr, "Failed to create table\n");
    return -1;
}

// GOOD: Check return values
if (d_SetDataInTable(table, &key, &val) != 0) {
    fprintf(stderr, "Failed to insert\n");
}

// GOOD: Check for NULL on retrieval
void* result = d_GetDataFromTable(table, &key);
if (result == NULL) {
    printf("Key not found\n");
} else {
    // Use result
}
```

### ✅ Common Patterns

**Word Frequency Counter:**
```c
dTable_t* counts = d_InitTable(sizeof(char*), sizeof(int),
                                d_HashString, d_CompareString, 16);

char* words[] = {"foo", "bar", "foo", "baz", "foo", "bar"};
for (int i = 0; i < 6; i++) {
    int* count = (int*)d_GetDataFromTable(counts, &words[i]);
    if (count) {
        (*count)++;  // Increment existing
    } else {
        int one = 1;
        d_SetDataInTable(counts, &words[i], &one);  // First occurrence
    }
}

// Print frequencies
dArray_t* all_words = d_GetAllKeysFromTable(counts);
for (size_t i = 0; i < all_words->count; i++) {
    char** word = (char**)d_IndexDataFromArray(all_words, i);
    int* count = (int*)d_GetDataFromTable(counts, word);
    printf("%s: %d\n", *word, *count);
}
// Output:
// foo: 3
// bar: 2
// baz: 1

d_DestroyArray(all_words);
d_DestroyTable(&counts);
```

**Entity Lookup System:**
```c
typedef struct {
    int id;
    char name[64];
    float health;
} Entity;

dTable_t* entities = d_InitTable(sizeof(int), sizeof(Entity*),
                                  d_HashInt, d_CompareInt, 128);

// Register entities
for (int i = 0; i < 100; i++) {
    Entity* e = malloc(sizeof(Entity));
    e->id = i;
    snprintf(e->name, 64, "Entity_%d", i);
    e->health = 100.0f;

    d_SetDataInTable(entities, &e->id, &e);
}

// Fast lookup by ID
int lookup_id = 42;
Entity** e_ptr = (Entity**)d_GetDataFromTable(entities, &lookup_id);
if (e_ptr) {
    Entity* e = *e_ptr;
    printf("Found: %s (%.1f HP)\n", e->name, e->health);
}

// Cleanup: free entities before destroying table
dArray_t* ids = d_GetAllKeysFromTable(entities);
for (size_t i = 0; i < ids->count; i++) {
    int* id = (int*)d_IndexDataFromArray(ids, i);
    Entity** e_ptr = (Entity**)d_GetDataFromTable(entities, id);
    free(*e_ptr);
}
d_DestroyArray(ids);
d_DestroyTable(&entities);
```

**Configuration Map:**
```c
dTable_t* config = d_InitTable(sizeof(char*), sizeof(char*),
                                d_HashString, d_CompareString, 16);

// Load configuration
char* width_key = "window_width";
char* width_val = "1920";
d_SetDataInTable(config, &width_key, &width_val);

char* height_key = "window_height";
char* height_val = "1080";
d_SetDataInTable(config, &height_key, &height_val);

// Access config
char* lookup = "window_width";
char** val = (char**)d_GetDataFromTable(config, &lookup);
if (val) {
    int width = atoi(*val);
    printf("Width: %d\n", width);
}

d_DestroyTable(&config);
```

**Memoization Cache:**
```c
// Cache expensive function results
dTable_t* cache = d_InitTable(sizeof(int), sizeof(int),
                               d_HashInt, d_CompareInt, 64);

int fibonacci(int n, dTable_t* cache) {
    // Check cache
    int* cached = (int*)d_GetDataFromTable(cache, &n);
    if (cached) {
        return *cached;
    }

    // Compute
    int result;
    if (n <= 1) {
        result = n;
    } else {
        result = fibonacci(n - 1, cache) + fibonacci(n - 2, cache);
    }

    // Store in cache
    d_SetDataInTable(cache, &n, &result);
    return result;
}

// Usage
int fib_10 = fibonacci(10, cache);
printf("fib(10) = %d\n", fib_10);

d_DestroyTable(&cache);
```

### ⚠️ Common Pitfalls

**DON'T use the wrong key size:**
```c
// WRONG ❌ - sizeof(char) is 1, not pointer size
dTable_t* bad = d_InitTable(sizeof(char), sizeof(int), ...);

// RIGHT ✅ - sizeof(char*) for string keys
dTable_t* good = d_InitTable(sizeof(char*), sizeof(int), ...);
```

**DON'T forget the address-of operator:**
```c
char* key = "hello";
int value = 42;

// WRONG ❌
d_SetDataInTable(table, key, &value);

// RIGHT ✅
d_SetDataInTable(table, &key, &value);
```

**DON'T store stack pointers as values:**
```c
// WRONG ❌ - stores pointer to stack variable
int stack_var = 42;
int* ptr = &stack_var;
d_SetDataInTable(table, &key, &ptr);
// ptr becomes invalid when function returns!

// RIGHT ✅ - store the value directly
int value = 42;
d_SetDataInTable(table, &key, &value);

// OR allocate on heap
int* heap_ptr = malloc(sizeof(int));
*heap_ptr = 42;
d_SetDataInTable(table, &key, &heap_ptr);
// Remember to free heap_ptr before destroying table!
```

---

## Quick Reference Card

| Task | Code |
|------|------|
| **Create** | `d_InitTable(sizeof(K), sizeof(V), hash, cmp, buckets)` |
| **Destroy** | `d_DestroyTable(&table)` |
| **Insert/Update** | `d_SetDataInTable(table, &key, &val)` |
| **Get** | `(Type*)d_GetDataFromTable(table, &key)` |
| **Remove** | `d_RemoveDataFromTable(table, &key)` |
| **Exists?** | `d_CheckForKeyInTable(table, &key) == 0` |
| **Count** | `d_GetCountInTable(table)` |
| **Clear** | `d_ClearTable(table)` |
| **Rehash** | `d_RehashTable(table, new_buckets)` |
| **Get Keys** | `d_GetAllKeysFromTable(table)` (destroy result!) |
| **Get Values** | `d_GetAllValuesFromTable(table)` (destroy result!) |

---

**🏗️ Part of the Daedalus Library**
*Master-crafted tools for the MIDAS Toolchain*

For more documentation, see:
- [Dynamic Strings](Usage-Strings.md)
- [Dynamic Arrays](Usage-Arrays.md)
- [Static Hash Tables](Usage-Static-Tables.md)
- [Logging System](Usage-Logging.md)
