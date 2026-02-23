# Dynamic Hash Tables (`dTable_t`) - Quick Start

A hash table that maps keys to values. Both keys and values are stored by copy (like `dArray_t`). It rehashes automatically when the load gets too high.

## Why use it?

**Generic** — any key type, any value type

**Auto-rehashing** — grows buckets when load factor gets high

**Built-in hash functions** — `d_HashInt`, `d_HashString`, `d_HashFloat`, etc.

**Built-in compare functions** — `d_CompareInt`, `d_CompareString`, etc.

## Getting Started

```c
#include <stdio.h>
#include <Daedalus.h>

int main(void)
{
    // String keys → int values
    dTable_t* scores = d_TableInit(
        sizeof(char*),       // key size
        sizeof(int),         // value size
        d_HashString,        // hash function
        d_CompareString,     // compare function
        16                   // initial buckets
    );

    char* name = "Alice";
    int score = 100;
    d_TableSet(scores, &name, &score);

    name = "Bob";
    score = 85;
    d_TableSet(scores, &name, &score);

    // Look up a value
    char* lookup = "Alice";
    int* result = (int*)d_TableGet(scores, &lookup);
    if (result) {
        printf("Alice's score: %d\n", *result);  // 100
    }

    d_TableDestroy(&scores);
}
```

**Note:** String keys are `char*` pointers — the table stores a copy of the pointer, so the underlying string must stay valid. For string-keyed tables, always use `d_HashString` / `d_CompareString`.

## Int Keys

```c
// Int keys → float values
dTable_t* prices = d_TableInit(
    sizeof(int), sizeof(float),
    d_HashInt, d_CompareInt, 16
);

int item_id = 42;
float price = 9.99f;
d_TableSet(prices, &item_id, &price);

float* p = (float*)d_TableGet(prices, &item_id);
printf("Price: %.2f\n", *p);  // 9.99

d_TableDestroy(&prices);
```

## Update, Check, Remove

```c
// Set overwrites if key exists
char* key = "health";
int val = 100;
d_TableSet(config, &key, &val);

val = 200;
d_TableSet(config, &key, &val);  // updates to 200

// Check if key exists
if (d_TableHasKey(config, &key) == 0) {
    printf("Key exists\n");
}

// Remove a key
d_TableRemove(config, &key);

// Get count
printf("Entries: %zu\n", d_TableGetCount(config));
```

## Iterating

Two ways — get all keys/values, or use a callback:

```c
// Option 1: Get all keys
dArray_t* keys = d_TableGetAllKeys(table);
for (size_t i = 0; i < keys->count; i++) {
    char** key = (char**)d_ArrayGet(keys, i);
    int* val = (int*)d_TableGet(table, key);
    printf("%s = %d\n", *key, *val);
}
d_ArrayDestroy(keys);  // you must destroy the returned array

// Option 2: Callback
void print_entry(const void* key, size_t key_size,
                 const void* value, size_t value_size,
                 void* user_data)
{
    printf("%s = %d\n", *(char**)key, *(int*)value);
}

d_TableForEach(table, print_entry, NULL);
```

## Built-in Hash & Compare Functions

| Type | Hash | Compare |
|------|------|---------|
| `int` | `d_HashInt` | `d_CompareInt` |
| `char*` (string ptr) | `d_HashString` | `d_CompareString` |
| `char[]` (literal) | `d_HashStringLiteral` | `d_CompareStringLiteral` |
| `float` | `d_HashFloat` | `d_CompareFloat` |
| `double` | `d_HashDouble` | `d_CompareDouble` |
| Binary blob | `d_HashBinary` | `d_CompareBinary` |
| Pointer address | `d_HashPointer` | `d_ComparePointer` |
| Case-insensitive | `d_HashStringCaseInsensitive` | `d_CompareStringCaseInsensitive` |

## API Quick Reference

| Function | What it does |
|----------|-------------|
| `d_TableInit(key_sz, val_sz, hash, cmp, buckets)` | Create table |
| `d_TableDestroy(&table)` | Free everything. Sets pointer to NULL |
| `d_TableSet(table, key, value)` | Insert or update |
| `d_TableGet(table, key)` | Get value pointer. NULL if not found |
| `d_TableRemove(table, key)` | Remove key-value pair |
| `d_TableHasKey(table, key)` | 0 if exists, 1 if not |
| `d_TableGetCount(table)` | Number of entries |
| `d_ClearTable(table)` | Remove all entries, keep structure |
| `d_TableRehash(table, new_buckets)` | Resize buckets (0 = auto-double) |
| `d_TableGetAllKeys(table)` | Returns `dArray_t*` of key copies (you destroy it) |
| `d_TableGetAllValues(table)` | Returns `dArray_t*` of value copies (you destroy it) |
| `d_TableForEach(table, callback, data)` | Call function on each entry |

---

**Remember:** `d_TableDestroy` takes a `dTable_t**` (pointer to pointer) and NULLs it for you. Always pass `&table`, not `table`.
