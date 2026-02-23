# Static Hash Tables (`dStaticTable_t`) - Quick Start

A hash table where the keys are fixed at creation. You can update values, but you can never add or remove keys. Good for configs, registries, and enum-to-data mappings where you know all keys up front.

## When to use this instead of `dTable_t`?

- All keys known at initialization time
- Config tables, game settings, entity registries
- You want predictable memory (no rehashing)
- Embedded or real-time systems

For dynamic key sets, use [[Dynamic Tables|Tables-‐-Quick-Start]].

## Getting Started

```c
#include <stdio.h>
#include <Daedalus.h>

int main(void)
{
    // Define keys and initial values
    int keys[] = {1, 2, 3};
    char* values[] = {"one", "two", "three"};

    // Build pointer arrays (required by API)
    const void* key_ptrs[3];
    const void* value_ptrs[3];
    for (int i = 0; i < 3; i++) {
        key_ptrs[i] = &keys[i];
        value_ptrs[i] = &values[i];
    }

    dStaticTable_t* table = d_InitStaticTable(
        sizeof(int),         // key size
        sizeof(char*),       // value size
        d_HashInt,           // hash function
        d_CompareInt,        // compare function
        8,                   // buckets
        key_ptrs,            // keys
        value_ptrs,          // initial values
        3                    // number of keys
    );

    // Look up a value
    int key = 2;
    char** result = (char**)d_StaticTableGet(table, &key);
    if (result) {
        printf("Key 2 = %s\n", *result);  // "two"
    }

    // Update a value (can't add new keys!)
    char* new_val = "TWO";
    d_StaticTableSet(table, &key, &new_val);

    d_StaticTableDestroy(&table);
}
```

## Game Config Example

```c
typedef enum {
    CONFIG_WIDTH,
    CONFIG_HEIGHT,
    CONFIG_VOLUME,
    CONFIG_FPS
} ConfigKey;

ConfigKey keys[] = {CONFIG_WIDTH, CONFIG_HEIGHT, CONFIG_VOLUME, CONFIG_FPS};
int defaults[] = {1920, 1080, 75, 60};

const void* key_ptrs[4];
const void* value_ptrs[4];
for (int i = 0; i < 4; i++) {
    key_ptrs[i] = &keys[i];
    value_ptrs[i] = &defaults[i];
}

dStaticTable_t* config = d_InitStaticTable(
    sizeof(ConfigKey), sizeof(int),
    d_HashInt, d_CompareInt, 8,
    key_ptrs, value_ptrs, 4
);

// Read config
ConfigKey k = CONFIG_WIDTH;
int* width = (int*)d_StaticTableGet(config, &k);
printf("Width: %d\n", *width);  // 1920

// Update config
int new_width = 2560;
d_StaticTableSet(config, &k, &new_width);

d_StaticTableDestroy(&config);
```

## Iterating

```c
void print_entry(const void* key, size_t key_size,
                 const void* value, size_t value_size,
                 void* user_data)
{
    printf("Key %d = %d\n", *(int*)key, *(int*)value);
}

d_StaticTableIterate(config, print_entry, NULL);
```

## File Persistence

```c
// Save
d_StaticTableSaveToFile("config.dat", config);

// Load (must provide same hash/compare functions)
dStaticTable_t* loaded = d_LoadStaticTableFromFile(
    "config.dat", d_HashInt, d_CompareInt
);
```

## API Quick Reference

| Function | What it does |
|----------|-------------|
| `d_InitStaticTable(key_sz, val_sz, hash, cmp, buckets, keys, vals, count)` | Create with fixed keys |
| `d_StaticTableDestroy(&table)` | Free everything |
| `d_StaticTableSet(table, key, value)` | Update existing key's value. Fails if key unknown |
| `d_StaticTableGet(table, key)` | Get value pointer. NULL if not found |
| `d_StaticTableHasKey(table, key)` | 0 if exists, 1 if not |
| `d_StaticTableGetKeyCount(table)` | Number of fixed keys |
| `d_StaticTableClear(table)` | Reset to uninitialized state |
| `d_StaticTableGetAllKeys(table)` | Returns `dArray_t*` of key copies (you destroy it) |
| `d_StaticTableGetAllValues(table)` | Returns `dArray_t*` of value copies (you destroy it) |
| `d_StaticTableGetStats(table, min, max, avg, empty)` | Bucket distribution stats |
| `d_StaticTableIterate(table, callback, data)` | Call function on each entry |
| `d_StaticTableSaveToFile(filename, table)` | Save to binary file |
| `d_LoadStaticTableFromFile(filename, hash, cmp)` | Load from binary file |

---

**Remember:** Keys are immutable. `d_StaticTableSet` on a non-existent key will fail — you can only update values for keys that were set at init time.
