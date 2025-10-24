## Daedalus Strings

**Dynamically Grows** - keep adding to it!
**Memory Safe** - just remember to `d_DestroyString`
**Easy Formatting** - `d_FormatString`
**Pythonic Functions** - `d_JoinStrings`, `d_SliceString`

## Getting Started

1. Setup your main.c:

```c
#include <stdio.h>
#include <stdlib.h>
#include <Daedalus.h>

int main( int argc, char* argv[] )
{
    dString_t* my_string =  d_StringInit(); // create the string

    // Alter the string...

    d_StringDestroy(my_string);
};
```

- `d_StringInit()` creates and allocates memory for your dynamic string under the `my_string` variable.
- `d_StringDestroy(my_string)` destroys and de-allocates the memory for the string. This is important and necessary to avoid memory leaks.

2. Appending to Strings
