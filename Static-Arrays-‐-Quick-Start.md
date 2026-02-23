# Static Arrays (`dStaticArray_t`) - Quick Start

A fixed-capacity array. You set the size once at creation and it never grows. If you try to add past capacity, it fails. Good for when you know the max size up front and want predictable memory.

## When to use this?

- You know the max element count at init time
- You want zero reallocations (embedded, real-time)
- You need to save/load arrays to/from files
- You want iterator callbacks

For most cases, [[Dynamic Arrays|Arrays-‐-Quick-Start]] (`dArray_t`) is the better default.

## Getting Started

```c
#include <stdio.h>
#include <stdlib.h>
#include <Daedalus.h>

int main(void)
{
    // Fixed array of 4 ints
    dStaticArray_t* arr = d_InitStaticArray(4, sizeof(int));

    int a = 10, b = 20, c = 30;
    d_StaticArrayAppend(arr, &a);
    d_StaticArrayAppend(arr, &b);
    d_StaticArrayAppend(arr, &c);

    printf("Used: %d / %d\n", arr->count, arr->capacity);

    for (int i = 0; i < arr->count; i++) {
        int* val = (int*)d_StaticArrayGet(arr, i);
        printf("%d\n", *val);
    }

    d_StaticArrayDestroy(arr);
}
```

**Output:**
```
Used: 3 / 4
10
20
30
```

## Checking Free Space

```c
size_t free_slots = d_StaticArrayGetFreeSpace(arr);
printf("Room for %zu more\n", free_slots);

// Append returns 1 if the array is full
int val = 99;
if (d_StaticArrayAppend(arr, &val) != 0) {
    printf("Array is full!\n");
}
```

## File Persistence

Save an array to a binary file and load it back:

```c
// Save
d_StaticArraySaveToFile("data.bin", arr);

// Load (returns a new array)
dStaticArray_t* loaded = d_LoadStaticArrayFromFile("data.bin");

if (loaded) {
    printf("Loaded %d elements\n", loaded->count);
    d_StaticArrayDestroy(loaded);
}
```

The file format includes a magic number and version — corrupted or wrong files are rejected.

## Iterating with a Callback

```c
void print_element(size_t index, const void* element, size_t element_size, void* user_data)
{
    const int* val = (const int*)element;
    printf("[%zu] = %d\n", index, *val);
}

d_StaticArrayIterate(arr, print_element, NULL);
```

## API Quick Reference

| Function | What it does |
|----------|-------------|
| `d_InitStaticArray(capacity, element_size)` | Create fixed-size array |
| `d_StaticArrayDestroy(array)` | Free everything |
| `d_StaticArrayAppend(array, data)` | Add to end. Fails if full |
| `d_StaticArrayGet(array, index)` | Get pointer at index |
| `d_StaticArrayPop(array)` | Remove and return last element |
| `d_StaticArrayGetFreeSpace(array)` | Remaining slots |
| `d_StaticArrayFill(array, value, count)` | Fill with N copies of a value |
| `d_StaticArrayPeekRawMemory(array)` | Direct access to internal buffer |
| `d_StaticArraySaveToFile(filename, array)` | Save to binary file |
| `d_LoadStaticArrayFromFile(filename)` | Load from binary file |
| `d_StaticArrayIterate(array, callback, data)` | Call function on each element |

---

**Remember:** Static arrays never grow. If you find yourself needing to resize, switch to [[Dynamic Arrays|Arrays-‐-Quick-Start]].
