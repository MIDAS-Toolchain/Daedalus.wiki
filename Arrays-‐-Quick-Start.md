# Dynamic Arrays (`dArray_t`) - Quick Start

The workhorse of Daedalus. A resizable array that stores any type by value — ints, floats, structs, whatever. It grows automatically when you add things.

## Why use it?

**Auto-growing** — just keep appending, it handles reallocation

**Type-generic** — stores any fixed-size type via `memcpy`

**Value semantics** — copies your data in, no pointer headaches

**Simple lifecycle** — init, use, destroy

## Getting Started

```c
#include <stdio.h>
#include <Daedalus.h>

int main(void)
{
    // Create an array of ints with initial capacity 4
    dArray_t* numbers = d_ArrayInit(4, sizeof(int));

    // Add some numbers
    int x = 10;
    d_ArrayAppend(numbers, &x);
    x = 20;
    d_ArrayAppend(numbers, &x);
    x = 30;
    d_ArrayAppend(numbers, &x);

    // Read them back
    for (size_t i = 0; i < numbers->count; i++) {
        int* val = (int*)d_ArrayGet(numbers, i);
        printf("%d\n", *val);
    }

    d_ArrayDestroy(numbers);
}
```

**Compile:** `gcc main.c -lDaedalus`

**Output:**
```
10
20
30
```

## Storing Structs

Works the same way — just pass `sizeof(YourStruct)`:

```c
typedef struct {
    float x, y;
    int health;
} Enemy;

dArray_t* enemies = d_ArrayInit(8, sizeof(Enemy));

Enemy goblin = {1.0f, 2.0f, 50};
Enemy skeleton = {5.0f, 3.0f, 30};

d_ArrayAppend(enemies, &goblin);
d_ArrayAppend(enemies, &skeleton);

// Get enemy by index
Enemy* e = (Enemy*)d_ArrayGet(enemies, 0);
printf("Goblin HP: %d\n", e->health);  // 50

d_ArrayDestroy(enemies);
```

The array copies the struct data in. Your local variables can go out of scope — the array has its own copy.

## Insert and Remove

```c
dArray_t* arr = d_ArrayInit(4, sizeof(int));

int a = 1, b = 2, c = 3;
d_ArrayAppend(arr, &a);  // [1]
d_ArrayAppend(arr, &b);  // [1, 2]
d_ArrayAppend(arr, &c);  // [1, 2, 3]

// Insert 99 at index 1
int val = 99;
d_ArrayInsert(arr, &val, 1);  // [1, 99, 2, 3]

// Remove index 0
d_ArrayRemove(arr, 0);  // [99, 2, 3]

// Pop the last element
int* last = (int*)d_ArrayPop(arr);  // returns pointer to 3, array is [99, 2]

d_ArrayDestroy(arr);
```

- `d_ArrayInsert` shifts elements right to make room
- `d_ArrayRemove` shifts elements left to fill the gap
- `d_ArrayPop` returns a pointer to the last element and decrements count

## API Quick Reference

| Function | What it does |
|----------|-------------|
| `d_ArrayInit(capacity, element_size)` | Create array. Returns `dArray_t*` or NULL |
| `d_ArrayDestroy(array)` | Free everything |
| `d_ArrayAppend(array, data)` | Add to end. Auto-grows |
| `d_ArrayGet(array, index)` | Get pointer to element at index |
| `d_ArrayPop(array)` | Remove and return last element |
| `d_ArrayInsert(array, data, index)` | Insert at position, shifts right |
| `d_ArrayRemove(array, index)` | Remove at position, shifts left |
| `d_ArrayClear(array)` | Reset count to 0 (keeps memory) |
| `d_ArrayResize(array, new_bytes)` | Resize to exact byte count |
| `d_ArrayGrow(array, extra_bytes)` | Add bytes to current capacity |
| `d_ArrayTrimCapacity(array)` | Shrink capacity to match count |
| `d_ArrayEnsureCapacity(array, min)` | Guarantee at least `min` slots |

All functions that return `int` use `0` for success, `1` for failure.

---

**Remember:** `dArray_t` copies your data by value. If you're storing pointers and need the array to manage their lifetime, look at [[Raw Pointer Arrays|Raw-Arrays-‐-Quick-Start]] instead.
