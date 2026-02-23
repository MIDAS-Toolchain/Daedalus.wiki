# Daedalus

A C library that makes data structures and math feel less painful. Part of the [MIDAS Toolchain](https://github.com/McCoy1701).

## Philosophy

Everything in Daedalus is built around two ideas:

1. **Arrays and tables are your primitives.** Need a list? `dArray_t`. Need a map? `dTable_t`. Need to store pointers? `dRawArray_t`. Fixed size? `dStaticArray_t`. They all follow the same init/use/destroy pattern.

2. **You shouldn't have to think about memory constantly.** Arrays grow automatically. Strings handle their own buffers. Tables rehash themselves. You just `Init`, use it, and `Destroy` when you're done.

## Guides

### Data Structures
- [[Dynamic Arrays|Arrays-‐-Quick-Start]] — The core. Resizable, type-generic, auto-growing.
- [[Static Arrays|Static-Arrays-‐-Quick-Start]] — Fixed capacity, file persistence, predictable memory.
- [[Raw Pointer Arrays|Raw-Arrays-‐-Quick-Start]] — Store raw `void*` pointers. You manage lifetime.


### Collections
- [[Dynamic Tables|Tables-‐-Quick-Start]] — Hash tables with automatic rehashing.
- [[Static Tables|Static-Tables-‐-Quick-Start]] — Fixed-key hash tables for configs and registries.

### Text
- [[Dynamic Strings|Strings-‐-Quick-Start]] — Python-like string ops: append, format, slice, template.

### Utilities
- [[Logging|Logging-‐-Quick-Start]] — Leveled logging with handlers, contexts, and throttling.

### Data Formats
- [[DUF Reference|DUF---Reference]] — Daedalus Unified Format for game config files.

## Quick Pattern

Every Daedalus type follows the same lifecycle:

```c
Type_t* thing = d_TypeInit(...);  // create
// ... use it ...
d_TypeDestroy(thing);             // clean up
```

That's it. No ownership flags, no reference counting. You create it, you destroy it.

## Install

```sh
git clone https://github.com/McCoy1701/Daedalus.git
cd Daedalus
make shared
sudo make install
```

Then: `gcc your_code.c -lDaedalus`
