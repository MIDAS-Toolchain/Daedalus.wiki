# Raw Pointer Arrays (`dRawArray_t`) - Quick Start

An array of `void*` pointers. Unlike `dArray_t`, this stores pointers directly — not copies of your data. You're in charge of what those pointers point to and when to free them.

## When to use this instead of `dArray_t`?

Most of the time, you want `dArray_t`. Use `dRawArray_t` when:

- You're storing heap-allocated objects and want pointer semantics
- You need to share the same object across multiple data structures
- You want to free elements selectively
- You're building something like a scene graph or entity list

## Getting Started

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <Daedalus.h>

int main(void)
{
    dRawArray_t* names = d_RawArrayInit(4);

    // Store heap-allocated strings
    d_RawArrayAppend(names, strdup("Alice"));
    d_RawArrayAppend(names, strdup("Bob"));
    d_RawArrayAppend(names, strdup("Charlie"));

    for (int i = 0; i < names->count; i++) {
        char* name = (char*)d_RawArrayGet(names, i);
        printf("%s\n", name);
    }

    // Destroy and free all elements (malloced = 1)
    d_RawArrayDestroy(names, 1);
}
```

**Output:**
```
Alice
Bob
Charlie
```

## The `malloced` Flag

`d_RawArrayDestroy` takes a second argument:

```c
d_RawArrayDestroy(array, 1);  // free each element, then free the array
d_RawArrayDestroy(array, 0);  // just free the array, leave elements alone
```

Use `0` when the pointers point to stack data or memory owned by something else. Use `1` when the array owns the heap-allocated elements.

## Insert, Remove, and Find

```c
dRawArray_t* arr = d_RawArrayInit(4);

char* a = strdup("first");
char* b = strdup("second");
char* c = strdup("third");

d_RawArrayAppend(arr, a);
d_RawArrayAppend(arr, b);
d_RawArrayAppend(arr, c);

// Insert at index 1
char* d = strdup("inserted");
d_RawArrayInsert(arr, d, 1);  // [first, inserted, second, third]

// Remove by index (sets slot to NULL, does NOT shift)
d_RawArrayRemove(arr, 0);  // [NULL, inserted, second, third]

// Remove by pointer value (finds and NULLs it)
d_RawArrayRemoveByReference(arr, b);  // [NULL, inserted, NULL, third]

// Pop last element
char* last = (char*)d_RawArrayPop(arr);  // returns "third"
free(last);

d_RawArrayDestroy(arr, 1);
```

**Important:** `d_RawArrayRemove` does NOT shift elements — it just sets the slot to NULL. This is different from `dArray_t` where remove compacts the array.

## API Quick Reference

| Function | What it does |
|----------|-------------|
| `d_RawArrayInit(capacity)` | Create array. Returns `dRawArray_t*` or NULL |
| `d_RawArrayDestroy(array, malloced)` | Free array. If `malloced`, frees each element too |
| `d_RawArrayAppend(array, ptr)` | Add pointer to end. Auto-grows |
| `d_RawArrayGet(array, index)` | Get pointer at index |
| `d_RawArrayPop(array)` | Remove and return last pointer |
| `d_RawArrayInsert(array, ptr, index)` | Insert at position, shifts right |
| `d_RawArrayRemove(array, index)` | Set slot to NULL (no shifting) |
| `d_RawArrayRemoveByReference(array, ptr)` | Find pointer and set to NULL |
| `d_RawArrayClear(array, free_elements)` | Clear all. If `free_elements`, frees each one |
| `d_RawArrayResize(array)` | Double the capacity |
| `d_RawArrayGrow(array, additional)` | Add N more slots |
| `d_RawArrayEnsureCapacity(array, min)` | Guarantee at least `min` slots |

---

**Remember:** `dRawArray_t` stores pointers, not copies. You decide when to `free()` what they point to. For most use cases, [[Dynamic Arrays|Arrays-‐-Quick-Start]] (`dArray_t`) is simpler and safer.
