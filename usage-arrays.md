# Dynamic Arrays (`dArray_t`) - Usage Guide

## Table of Contents
- [Overview](#overview)
- [Structure Definition](#structure-definition)
- [Quick Start](#quick-start)
- [Core Operations](#core-operations)
- [Memory Management](#memory-management)
- [Insertion and Removal](#insertion-and-removal)
- [Working with Different Types](#working-with-different-types)
- [Advanced Patterns](#advanced-patterns)
- [Complete API Reference](#complete-api-reference)
- [Best Practices](#best-practices)

---

## Overview

**`dArray_t`** is a type-safe dynamic array implementation that automatically grows as needed, providing C++ `std::vector`-like functionality with a clean C API.

### Why Use `dArray_t`?

- ✅ **Type-agnostic** - stores any type (int, float, struct, pointers)
- ✅ **Automatic growth** - no manual reallocation needed
- ✅ **Efficient** - doubling growth strategy minimizes reallocations
- ✅ **Safe** - bounds checking and proper memory management
- ✅ **Flexible** - insert/remove at any position, use as stack
- ✅ **Predictable** - explicit capacity control when needed

### Common Use Cases

- Dynamic lists of game entities, particles, or objects
- Building collections of unknown size
- Stack/queue implementations
- Generic containers for any data type
- Returning variable-sized results from functions

---

## Structure Definition

```c
typedef struct {
    size_t capacity;      // Maximum elements before reallocation
    size_t count;         // Current number of active elements
    size_t element_size;  // Size in bytes of each element
    void* data;           // Pointer to contiguous memory block
} dArray_t;
```

### Field Descriptions

| Field | Description |
|-------|-------------|
| `capacity` | Total slots allocated (may be larger than `count`) |
| `count` | Number of elements currently stored |
| `element_size` | Size of each element in bytes (set at creation) |
| `data` | Pointer to the actual array data |

> ⚠️ **Warning:** Never modify these fields directly. Always use the provided API functions.

---

## Quick Start

### Basic Lifecycle

```c
#include <Daedalus.h>

// 1. Create array for integers with initial capacity of 10
dArray_t* numbers = d_InitArray(10, sizeof(int));

// 2. Add elements
int value = 42;
d_AppendDataToArray(numbers, &value);

value = 99;
d_AppendDataToArray(numbers, &value);

// 3. Access elements
int* first = (int*)d_IndexDataFromArray(numbers, 0);
printf("First element: %d\n", *first);  // Output: 42

// 4. Clean up
d_DestroyArray(numbers);
```

### Quick Example: Storing Player Scores

```c
typedef struct {
    char name[32];
    int score;
} Player;

// Create array for 5 players (will grow automatically)
dArray_t* players = d_InitArray(5, sizeof(Player));

// Add players
Player p1 = {"Alice", 1500};
d_AppendDataToArray(players, &p1);

Player p2 = {"Bob", 1200};
d_AppendDataToArray(players, &p2);

// Access player data
Player* first_player = (Player*)d_IndexDataFromArray(players, 0);
printf("%s scored %d\n", first_player->name, first_player->score);

d_DestroyArray(players);
```

---

## Core Operations

### Creating and Destroying Arrays

| Function | Description | Returns |
|----------|-------------|---------|
| `d_InitArray(capacity, element_size)` | Create new array | `dArray_t*` or `NULL` |
| `d_DestroyArray(array)` | Free all memory | `0` on success, `1` on failure |

```c
// Create array with initial capacity
dArray_t* ints = d_InitArray(10, sizeof(int));
if (ints == NULL) {
    fprintf(stderr, "Failed to allocate array\n");
    return -1;
}

// Create array with zero capacity (grows on first append)
dArray_t* floats = d_InitArray(0, sizeof(float));

// Clean up
d_DestroyArray(ints);
d_DestroyArray(floats);
```

**Important Notes:**
- `capacity` can be 0 (array grows on first append)
- `element_size` must be > 0
- Always destroy arrays when done to prevent leaks
- After `d_DestroyArray()`, the pointer is invalid

### Appending Elements

```c
dArray_t* arr = d_InitArray(2, sizeof(int));

// Append elements (array grows automatically)
for (int i = 0; i < 10; i++) {
    d_AppendDataToArray(arr, &i);
}

printf("Count: %zu, Capacity: %zu\n", arr->count, arr->capacity);
// Output: Count: 10, Capacity: 16 (grew from 2 → 4 → 8 → 16)

d_DestroyArray(arr);
```

**Append Behavior:**
- Automatically grows when `count >= capacity`
- Uses doubling strategy (capacity: 0 → 1 → 2 → 4 → 8 → 16...)
- Copies `element_size` bytes from the data pointer
- Returns `0` on success, `1` on failure
- Fails if array or data is `NULL`, or if realloc fails

### Accessing Elements

```c
dArray_t* arr = d_InitArray(5, sizeof(int));

// Add some values
for (int i = 0; i < 5; i++) {
    d_AppendDataToArray(arr, &i);
}

// Access by index
for (size_t i = 0; i < arr->count; i++) {
    int* value = (int*)d_IndexDataFromArray(arr, i);
    if (value != NULL) {
        printf("%d ", *value);  // Output: 0 1 2 3 4
    }
}
printf("\n");

d_DestroyArray(arr);
```

**Access Behavior:**
- Returns pointer to element, or `NULL` if out of bounds
- Index must be `< count` (not `< capacity`)
- Pointer valid until array is modified or destroyed
- Can modify element through returned pointer

**Modifying Elements:**
```c
int* element = (int*)d_IndexDataFromArray(arr, 2);
if (element) {
    *element = 999;  // Modify in place
}
```

### Stack Operations (Pop)

```c
dArray_t* stack = d_InitArray(0, sizeof(int));

// Push values
for (int i = 1; i <= 5; i++) {
    d_AppendDataToArray(stack, &i);
}

// Pop values
while (stack->count > 0) {
    int* value = (int*)d_PopDataFromArray(stack);
    printf("%d ", *value);  // Output: 5 4 3 2 1
}
printf("\n");

d_DestroyArray(stack);
```

**Pop Behavior:**
- Returns pointer to last element
- Decrements `count` but doesn't free memory
- Returns `NULL` if array is empty
- Returned pointer valid until next modification
- Does NOT reallocate (use `d_TrimCapacityOfArray()` to reclaim)

---

## Memory Management

### Resizing Arrays

```c
dArray_t* arr = d_InitArray(5, sizeof(int));
printf("Initial capacity: %zu\n", arr->capacity);  // 5

// Resize to hold 20 elements
d_ResizeArray(arr, 20 * sizeof(int));
printf("New capacity: %zu\n", arr->capacity);  // 20

// Resize to zero (frees data, resets to empty)
d_ResizeArray(arr, 0);
printf("After zero resize - capacity: %zu, count: %zu\n",
       arr->capacity, arr->count);  // 0, 0

d_DestroyArray(arr);
```

**Resize Behavior:**
- Takes size in **bytes** (not elements)
- Growing: existing data preserved
- Shrinking: truncates `count` if needed
- Zero size: frees data buffer, resets to empty state
- May invalidate pointers from `d_IndexDataFromArray()`

### Growing Arrays

Convenience function for adding capacity:

```c
dArray_t* arr = d_InitArray(10, sizeof(int));

// Add space for 10 more elements
d_GrowArray(arr, 10 * sizeof(int));
printf("Capacity: %zu\n", arr->capacity);  // 20

d_DestroyArray(arr);
```

Equivalent to:
```c
size_t current_bytes = arr->capacity * arr->element_size;
d_ResizeArray(arr, current_bytes + additional_bytes);
```

### Capacity Optimization

**Ensure Minimum Capacity:**
```c
dArray_t* arr = d_InitArray(0, sizeof(int));

// Pre-allocate for bulk operations
d_EnsureCapacityOfArray(arr, 1000);
printf("Capacity: %zu\n", arr->capacity);  // At least 1000

// Add 1000 elements without reallocation
for (int i = 0; i < 1000; i++) {
    d_AppendDataToArray(arr, &i);  // No realloc needed!
}

d_DestroyArray(arr);
```

**Ensure Features:**
- Grows array to at least `min_capacity` elements
- Uses exponential growth (keeps doubling until target reached)
- Never shrinks the array
- Returns `0` if already sufficient capacity
- Useful before bulk append operations

**Trim Excess Capacity:**
```c
dArray_t* arr = d_InitArray(100, sizeof(int));

// Add only 10 elements
for (int i = 0; i < 10; i++) {
    d_AppendDataToArray(arr, &i);
}

printf("Before trim - capacity: %zu, count: %zu\n",
       arr->capacity, arr->count);  // 100, 10

// Reclaim unused memory
d_TrimCapacityOfArray(arr);

printf("After trim - capacity: %zu, count: %zu\n",
       arr->capacity, arr->count);  // 10, 10

d_DestroyArray(arr);
```

**Trim Features:**
- Shrinks capacity to exactly match count
- Frees unused memory
- Useful after bulk removals
- Does nothing if already optimal
- If array is empty, frees data buffer

---

## Insertion and Removal

### Inserting at Index

```c
dArray_t* arr = d_InitArray(5, sizeof(int));

// Add initial elements: [0, 1, 2, 3, 4]
for (int i = 0; i < 5; i++) {
    d_AppendDataToArray(arr, &i);
}

// Insert 99 at index 2
int value = 99;
d_InsertDataIntoArray(arr, &value, 2);

// Result: [0, 1, 99, 2, 3, 4]
for (size_t i = 0; i < arr->count; i++) {
    int* v = (int*)d_IndexDataFromArray(arr, i);
    printf("%d ", *v);
}
printf("\n");

d_DestroyArray(arr);
```

**Insert Behavior:**
- Inserts element at specified index
- Shifts existing elements to the right
- Index must be `<= count` (can insert at end)
- Grows array if needed (doubling strategy)
- Uses `memmove` for safe overlapping memory
- Returns `0` on success, `1` on failure

**Insert at End (equivalent to append):**
```c
int val = 42;
d_InsertDataIntoArray(arr, &val, arr->count);  // Same as d_AppendDataToArray
```

### Removing from Index

```c
dArray_t* arr = d_InitArray(5, sizeof(int));

// Add elements: [10, 20, 30, 40, 50]
int values[] = {10, 20, 30, 40, 50};
for (int i = 0; i < 5; i++) {
    d_AppendDataToArray(arr, &values[i]);
}

// Remove element at index 2 (value 30)
d_RemoveDataFromArray(arr, 2);

// Result: [10, 20, 40, 50]
for (size_t i = 0; i < arr->count; i++) {
    int* v = (int*)d_IndexDataFromArray(arr, i);
    printf("%d ", *v);
}
printf("\n");

d_DestroyArray(arr);
```

**Remove Behavior:**
- Removes element at specified index
- Shifts remaining elements to the left
- Index must be `< count`
- Does NOT shrink capacity (use `d_TrimCapacityOfArray()`)
- Uses `memmove` for safe overlapping memory
- Returns `0` on success, `1` on failure

**Remove Last Element (use pop instead):**
```c
// Less efficient
d_RemoveDataFromArray(arr, arr->count - 1);

// More efficient
d_PopDataFromArray(arr);
```

---

## Working with Different Types

### Storing Integers

```c
dArray_t* ints = d_InitArray(5, sizeof(int));

int values[] = {10, 20, 30, 40, 50};
for (int i = 0; i < 5; i++) {
    d_AppendDataToArray(ints, &values[i]);
}

// Access
int* ptr = (int*)d_IndexDataFromArray(ints, 2);
printf("Value: %d\n", *ptr);  // Output: 30

d_DestroyArray(ints);
```

### Storing Floats

```c
dArray_t* floats = d_InitArray(3, sizeof(float));

float pi = 3.14159f;
float e = 2.71828f;
d_AppendDataToArray(floats, &pi);
d_AppendDataToArray(floats, &e);

// Access
float* val = (float*)d_IndexDataFromArray(floats, 0);
printf("Pi: %.5f\n", *val);  // Output: 3.14159

d_DestroyArray(floats);
```

### Storing Structs

```c
typedef struct {
    float x, y, z;
} Vector3;

dArray_t* vectors = d_InitArray(10, sizeof(Vector3));

Vector3 v1 = {1.0f, 2.0f, 3.0f};
Vector3 v2 = {4.0f, 5.0f, 6.0f};

d_AppendDataToArray(vectors, &v1);
d_AppendDataToArray(vectors, &v2);

// Access
Vector3* v = (Vector3*)d_IndexDataFromArray(vectors, 1);
printf("Vector: (%.1f, %.1f, %.1f)\n", v->x, v->y, v->z);
// Output: Vector: (4.0, 5.0, 6.0)

d_DestroyArray(vectors);
```

### Storing Pointers (Pointer Arrays)

```c
typedef struct {
    char name[32];
    int health;
} Entity;

// Array of Entity pointers
dArray_t* entities = d_InitArray(5, sizeof(Entity*));

// Create entities on heap
Entity* player = malloc(sizeof(Entity));
strcpy(player->name, "Player");
player->health = 100;

Entity* enemy = malloc(sizeof(Entity));
strcpy(enemy->name, "Enemy");
enemy->health = 50;

// Store pointers
d_AppendDataToArray(entities, &player);
d_AppendDataToArray(entities, &enemy);

// Access
Entity** entity_ptr = (Entity**)d_IndexDataFromArray(entities, 0);
Entity* e = *entity_ptr;  // Dereference to get actual Entity*
printf("%s has %d health\n", e->name, e->health);
// Output: Player has 100 health

// IMPORTANT: Free entities before destroying array
for (size_t i = 0; i < entities->count; i++) {
    Entity** ptr = (Entity**)d_IndexDataFromArray(entities, i);
    free(*ptr);
}
d_DestroyArray(entities);
```

**Pointer Array Pattern:**
```c
// Declaration
dArray_t* ptr_array = d_InitArray(10, sizeof(YourType*));

// Appending
YourType* obj = malloc(sizeof(YourType));
d_AppendDataToArray(ptr_array, &obj);  // Pass address of pointer

// Accessing
YourType** ptr_to_ptr = (YourType**)d_IndexDataFromArray(ptr_array, i);
YourType* actual_obj = *ptr_to_ptr;  // Dereference to get object

// Cleanup
for (size_t i = 0; i < ptr_array->count; i++) {
    YourType** p = (YourType**)d_IndexDataFromArray(ptr_array, i);
    free(*p);  // Free the object
}
d_DestroyArray(ptr_array);  // Free the array
```

---

## Advanced Patterns

### Pre-allocating for Performance

```c
// BAD: Multiple reallocations
dArray_t* bad = d_InitArray(0, sizeof(int));
for (int i = 0; i < 10000; i++) {
    d_AppendDataToArray(bad, &i);  // May realloc many times
}

// GOOD: Pre-allocate
dArray_t* good = d_InitArray(10000, sizeof(int));
for (int i = 0; i < 10000; i++) {
    d_AppendDataToArray(good, &i);  // No realloc needed
}

// ALSO GOOD: Ensure capacity
dArray_t* also_good = d_InitArray(0, sizeof(int));
d_EnsureCapacityOfArray(also_good, 10000);
for (int i = 0; i < 10000; i++) {
    d_AppendDataToArray(also_good, &i);  // No realloc needed
}

d_DestroyArray(bad);
d_DestroyArray(good);
d_DestroyArray(also_good);
```

### Using as a Stack

```c
typedef struct {
    dArray_t* stack;
} Stack;

void push(Stack* s, int value) {
    d_AppendDataToArray(s->stack, &value);
}

int pop(Stack* s, int* out_value) {
    if (s->stack->count == 0) return -1;

    int* val = (int*)d_PopDataFromArray(s->stack);
    *out_value = *val;
    return 0;
}

int peek(Stack* s, int* out_value) {
    if (s->stack->count == 0) return -1;

    int* val = (int*)d_IndexDataFromArray(s->stack, s->stack->count - 1);
    *out_value = *val;
    return 0;
}

// Usage
Stack stack = { d_InitArray(0, sizeof(int)) };
push(&stack, 10);
push(&stack, 20);
push(&stack, 30);

int val;
pop(&stack, &val);
printf("Popped: %d\n", val);  // Output: 30

d_DestroyArray(stack.stack);
```

### Building Results Dynamically

```c
// Function that returns dynamic array of prime numbers up to N
dArray_t* find_primes(int max) {
    dArray_t* primes = d_InitArray(0, sizeof(int));

    for (int n = 2; n <= max; n++) {
        int is_prime = 1;
        for (int i = 2; i * i <= n; i++) {
            if (n % i == 0) {
                is_prime = 0;
                break;
            }
        }
        if (is_prime) {
            d_AppendDataToArray(primes, &n);
        }
    }

    return primes;
}

// Usage
dArray_t* primes = find_primes(50);
printf("Found %zu primes: ", primes->count);
for (size_t i = 0; i < primes->count; i++) {
    int* p = (int*)d_IndexDataFromArray(primes, i);
    printf("%d ", *p);
}
printf("\n");
d_DestroyArray(primes);
```

### Particle System Example

```c
typedef struct {
    float x, y;
    float vx, vy;
    float lifetime;
} Particle;

typedef struct {
    dArray_t* particles;
} ParticleSystem;

ParticleSystem* create_particle_system() {
    ParticleSystem* ps = malloc(sizeof(ParticleSystem));
    ps->particles = d_InitArray(100, sizeof(Particle));
    return ps;
}

void spawn_particle(ParticleSystem* ps, float x, float y) {
    Particle p = {x, y, 0.0f, 0.0f, 1.0f};
    d_AppendDataToArray(ps->particles, &p);
}

void update_particles(ParticleSystem* ps, float dt) {
    // Update backwards to safely remove
    for (int i = (int)ps->particles->count - 1; i >= 0; i--) {
        Particle* p = (Particle*)d_IndexDataFromArray(ps->particles, i);

        p->x += p->vx * dt;
        p->y += p->vy * dt;
        p->lifetime -= dt;

        if (p->lifetime <= 0.0f) {
            d_RemoveDataFromArray(ps->particles, i);
        }
    }
}

void destroy_particle_system(ParticleSystem* ps) {
    d_DestroyArray(ps->particles);
    free(ps);
}

// Usage
ParticleSystem* ps = create_particle_system();
spawn_particle(ps, 100.0f, 200.0f);
spawn_particle(ps, 150.0f, 250.0f);

update_particles(ps, 0.016f);  // 60 FPS update

destroy_particle_system(ps);
```

### Array of Arrays

```c
// 2D array using array of arrays
typedef struct {
    dArray_t** rows;
    size_t num_rows;
} Matrix;

Matrix* create_matrix(size_t rows, size_t cols) {
    Matrix* m = malloc(sizeof(Matrix));
    m->num_rows = rows;
    m->rows = malloc(rows * sizeof(dArray_t*));

    for (size_t i = 0; i < rows; i++) {
        m->rows[i] = d_InitArray(cols, sizeof(int));
    }

    return m;
}

void set_value(Matrix* m, size_t row, size_t col, int value) {
    if (row < m->num_rows) {
        int* cell = (int*)d_IndexDataFromArray(m->rows[row], col);
        if (cell) *cell = value;
    }
}

int get_value(Matrix* m, size_t row, size_t col) {
    if (row < m->num_rows) {
        int* cell = (int*)d_IndexDataFromArray(m->rows[row], col);
        if (cell) return *cell;
    }
    return 0;
}

void destroy_matrix(Matrix* m) {
    for (size_t i = 0; i < m->num_rows; i++) {
        d_DestroyArray(m->rows[i]);
    }
    free(m->rows);
    free(m);
}

// Usage
Matrix* m = create_matrix(3, 3);
set_value(m, 1, 1, 42);
printf("Center: %d\n", get_value(m, 1, 1));  // Output: 42
destroy_matrix(m);
```

---

## Complete API Reference

### Core Functions

| Function | Purpose | Returns |
|----------|---------|---------|
| `d_InitArray(capacity, element_size)` | Create new array | `dArray_t*` or `NULL` |
| `d_DestroyArray(array)` | Free all memory | `0` on success, `1` on failure |

### Element Access

| Function | Purpose | Returns |
|----------|---------|---------|
| `d_AppendDataToArray(array, data)` | Add element to end | `0` on success, `1` on failure |
| `d_IndexDataFromArray(array, index)` | Get pointer to element | `void*` or `NULL` |
| `d_PopDataFromArray(array)` | Remove and return last element | `void*` or `NULL` |

### Insertion & Removal

| Function | Purpose | Returns |
|----------|---------|---------|
| `d_InsertDataIntoArray(array, data, index)` | Insert at index | `0` on success, `1` on failure |
| `d_RemoveDataFromArray(array, index)` | Remove at index | `0` on success, `1` on failure |

### Memory Management

| Function | Purpose | Returns |
|----------|---------|---------|
| `d_ResizeArray(array, new_size_bytes)` | Resize to exact size | `0` on success, `1` on failure |
| `d_GrowArray(array, additional_bytes)` | Add capacity | `0` on success, `1` on failure |
| `d_EnsureCapacityOfArray(array, min_capacity)` | Ensure minimum capacity | `0` on success, `1` on failure |
| `d_TrimCapacityOfArray(array)` | Shrink to fit | `0` on success, `1` on failure |

---

## Best Practices

### ✅ Memory Management

```c
// GOOD: Always check for NULL
dArray_t* arr = d_InitArray(10, sizeof(int));
if (arr == NULL) {
    return -1;
}

// GOOD: Always destroy
d_DestroyArray(arr);
```

```c
// GOOD: Free pointed-to objects before destroying pointer arrays
dArray_t* objects = d_InitArray(10, sizeof(MyObject*));
// ... add objects ...

// Free each object
for (size_t i = 0; i < objects->count; i++) {
    MyObject** ptr = (MyObject**)d_IndexDataFromArray(objects, i);
    free(*ptr);
}

// Then free the array
d_DestroyArray(objects);
```

### ✅ Performance Tips

```c
// GOOD: Pre-allocate when size is known
dArray_t* arr = d_InitArray(expected_size, sizeof(int));

// GOOD: Use EnsureCapacity before bulk operations
d_EnsureCapacityOfArray(arr, 1000);
for (int i = 0; i < 1000; i++) {
    d_AppendDataToArray(arr, &i);  // No reallocs!
}
```

```c
// GOOD: Trim after bulk removals
// ... remove many elements ...
d_TrimCapacityOfArray(arr);  // Reclaim memory
```

```c
// GOOD: Use pop for last element
d_PopDataFromArray(arr);  // O(1)

// AVOID: Remove last via RemoveData
d_RemoveDataFromArray(arr, arr->count - 1);  // O(1) but less clear
```

```c
// GOOD: Remove from end to start to avoid excessive shifting
for (int i = (int)arr->count - 1; i >= 0; i--) {
    if (should_remove(i)) {
        d_RemoveDataFromArray(arr, i);
    }
}

// AVOID: Remove from start (shifts entire array each time)
for (size_t i = 0; i < arr->count; i++) {
    if (should_remove(i)) {
        d_RemoveDataFromArray(arr, i);  // O(n) shift for each removal
        i--;  // Adjust index
    }
}
```

### ✅ Type Safety

```c
// GOOD: Use proper casting
int* value = (int*)d_IndexDataFromArray(arr, 0);

// GOOD: Check for NULL before dereferencing
int* val = (int*)d_IndexDataFromArray(arr, index);
if (val != NULL) {
    printf("%d\n", *val);
}

// AVOID: Dereferencing without NULL check
int* val = (int*)d_IndexDataFromArray(arr, index);
printf("%d\n", *val);  // May crash if index out of bounds!
```

### ✅ Bounds Checking

```c
// GOOD: Check bounds before access
if (index < arr->count) {
    int* val = (int*)d_IndexDataFromArray(arr, index);
    // Use val
}

// GOOD: Use count for iteration
for (size_t i = 0; i < arr->count; i++) {
    int* val = (int*)d_IndexDataFromArray(arr, i);
    // val is guaranteed valid
}

// AVOID: Using capacity for bounds
for (size_t i = 0; i < arr->capacity; i++) {  // WRONG!
    int* val = (int*)d_IndexDataFromArray(arr, i);  // May access uninitialized
}
```

### ✅ Pointer Lifetime

```c
// GOOD: Re-get pointers after modifications
int* ptr1 = (int*)d_IndexDataFromArray(arr, 0);
int val1 = *ptr1;  // Safe

d_AppendDataToArray(arr, &new_val);  // May realloc!

// ptr1 is now potentially invalid
int* ptr2 = (int*)d_IndexDataFromArray(arr, 0);  // Get fresh pointer
int val2 = *ptr2;  // Safe
```

```c
// AVOID: Holding pointers across modifications
int* ptr = (int*)d_IndexDataFromArray(arr, 0);
d_AppendDataToArray(arr, &val);  // ptr may be invalid now!
*ptr = 42;  // DANGER: Undefined behavior if array reallocated
```

### ✅ Common Patterns

**Filtering an array:**
```c
dArray_t* result = d_InitArray(0, sizeof(int));
for (size_t i = 0; i < arr->count; i++) {
    int* val = (int*)d_IndexDataFromArray(arr, i);
    if (*val % 2 == 0) {  // Keep even numbers
        d_AppendDataToArray(result, val);
    }
}
// Use result, then destroy
d_DestroyArray(result);
```

**Searching:**
```c
int find_index(dArray_t* arr, int target) {
    for (size_t i = 0; i < arr->count; i++) {
        int* val = (int*)d_IndexDataFromArray(arr, i);
        if (*val == target) {
            return (int)i;
        }
    }
    return -1;  // Not found
}
```

**Swapping elements:**
```c
void swap(dArray_t* arr, size_t i, size_t j) {
    if (i >= arr->count || j >= arr->count) return;

    // Get pointers
    void* a = d_IndexDataFromArray(arr, i);
    void* b = d_IndexDataFromArray(arr, j);

    // Swap via temporary buffer
    void* temp = malloc(arr->element_size);
    memcpy(temp, a, arr->element_size);
    memcpy(a, b, arr->element_size);
    memcpy(b, temp, arr->element_size);
    free(temp);
}
```

### ⚠️ Common Pitfalls

**DON'T modify struct members directly:**
```c
// WRONG ❌
arr->count = 0;  // Dangerous!
arr->capacity = 100;  // Dangerous!

// RIGHT ✅
d_ResizeArray(arr, 0);  // Clear properly
d_EnsureCapacityOfArray(arr, 100);  // Grow safely
```

**DON'T use capacity for logic:**
```c
// WRONG ❌
if (index < arr->capacity) { ... }

// RIGHT ✅
if (index < arr->count) { ... }
```

**DON'T forget element_size in manual calculations:**
```c
// WRONG ❌
d_ResizeArray(arr, 100);  // Only 100 bytes!

// RIGHT ✅
d_ResizeArray(arr, 100 * arr->element_size);  // 100 elements
// OR BETTER:
d_EnsureCapacityOfArray(arr, 100);  // Handles element_size
```

---

## Quick Reference Card

| Task | Function |
|------|----------|
| **Create** | `d_InitArray(capacity, sizeof(Type))` |
| **Destroy** | `d_DestroyArray(arr)` |
| **Append** | `d_AppendDataToArray(arr, &value)` |
| **Access** | `(Type*)d_IndexDataFromArray(arr, i)` |
| **Pop** | `(Type*)d_PopDataFromArray(arr)` |
| **Insert** | `d_InsertDataIntoArray(arr, &val, i)` |
| **Remove** | `d_RemoveDataFromArray(arr, i)` |
| **Pre-allocate** | `d_EnsureCapacityOfArray(arr, n)` |
| **Shrink** | `d_TrimCapacityOfArray(arr)` |
| **Count** | `arr->count` |
| **Capacity** | `arr->capacity` |

---

## Examples Gallery

### Example 1: Scoreboard

```c
typedef struct {
    char player[32];
    int score;
} Score;

dArray_t* scoreboard = d_InitArray(10, sizeof(Score));

// Add scores
Score s1 = {"Alice", 1500};
Score s2 = {"Bob", 1200};
Score s3 = {"Charlie", 1800};

d_AppendDataToArray(scoreboard, &s1);
d_AppendDataToArray(scoreboard, &s2);
d_AppendDataToArray(scoreboard, &s3);

// Sort by score (descending)
for (size_t i = 0; i < scoreboard->count - 1; i++) {
    for (size_t j = i + 1; j < scoreboard->count; j++) {
        Score* a = (Score*)d_IndexDataFromArray(scoreboard, i);
        Score* b = (Score*)d_IndexDataFromArray(scoreboard, j);
        if (b->score > a->score) {
            // Swap
            Score temp = *a;
            *a = *b;
            *b = temp;
        }
    }
}

// Display
for (size_t i = 0; i < scoreboard->count; i++) {
    Score* s = (Score*)d_IndexDataFromArray(scoreboard, i);
    printf("%zu. %s: %d\n", i + 1, s->player, s->score);
}

d_DestroyArray(scoreboard);
```

### Example 2: Command History

```c
dArray_t* history = d_InitArray(0, sizeof(char*));

void add_command(dArray_t* hist, const char* cmd) {
    char* copy = strdup(cmd);
    d_AppendDataToArray(hist, &copy);
}

void print_history(dArray_t* hist) {
    for (size_t i = 0; i < hist->count; i++) {
        char** cmd_ptr = (char**)d_IndexDataFromArray(hist, i);
        printf("%zu: %s\n", i + 1, *cmd_ptr);
    }
}

void free_history(dArray_t* hist) {
    for (size_t i = 0; i < hist->count; i++) {
        char** cmd = (char**)d_IndexDataFromArray(hist, i);
        free(*cmd);
    }
    d_DestroyArray(hist);
}

// Usage
add_command(history, "ls -la");
add_command(history, "cd /tmp");
add_command(history, "pwd");
print_history(history);
free_history(history);
```

### Example 3: Entity Component System

```c
typedef struct {
    int entity_id;
    float x, y;
} Position;

typedef struct {
    dArray_t* positions;
} World;

World* create_world() {
    World* w = malloc(sizeof(World));
    w->positions = d_InitArray(100, sizeof(Position));
    return w;
}

void add_entity(World* w, int id, float x, float y) {
    Position pos = {id, x, y};
    d_AppendDataToArray(w->positions, &pos);
}

void update_positions(World* w, float dx, float dy) {
    for (size_t i = 0; i < w->positions->count; i++) {
        Position* pos = (Position*)d_IndexDataFromArray(w->positions, i);
        pos->x += dx;
        pos->y += dy;
    }
}

void destroy_world(World* w) {
    d_DestroyArray(w->positions);
    free(w);
}
```

---

**🏗️ Part of the Daedalus Library**
*Master-crafted tools for the MIDAS Toolchain*

For more documentation, see:
- [Dynamic Strings](Usage-Strings.md)
- [Hash Tables](Usage-Tables.md)
- [Static Arrays](Usage-Static-Arrays.md)
- [Logging System](Usage-Logging.md)
