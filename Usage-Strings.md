## Daedalus Strings

**Dynamically Grows** - keep adding to it without worry!

**Memory Safe** - just remember to `d_DestroyString`

**Easy Formatting** - `d_StringFormat`, `d_StringTemplate`

**Pythonic Functions** - `d_StringJoin`, `d_StringSlice`

## Getting Started

1. Set up your Dynamic String in main.c:

```c
#include <stdio.h>
#include <stdlib.h>
#include <Daedalus.h>

int main( int argc, char* argv[] )
{
    dString_t* my_string =  d_StringInit(); // create the string

    // Alter the string...

    d_StringDestroy(my_string); // don't forget to destroy
};
```

- `d_StringInit()` creates and allocates memory for your dynamic string under the `my_string` variable.
- `d_StringDestroy(my_string)` destroys and de-allocates the memory for the string. This is important and necessary to avoid memory leaks.

**How to Compile:**
Follow the [install instructions](https://github.com/McCoy1701/Daedalus?tab=readme-ov-file#installation) for the library, if you haven't already.
```sh
gcc main.c -lDaedalus
```
No output is good output - Should create a `./a.out` for you to run. 

2. Append to my_string:

```c
int main( int argc, char* argv[] )
{
    dString_t* my_string =  d_StringInit(); // create the string

    char* message = "Hello World!";
    d_StringAppend(my_string, message, 0); // easy to add char*

    printf("message: %s\n", d_StringPeek(my_string));

    d_StringClear(my_string); // empty the string content

    int number = 42;
    d_StringAppendInt(my_string, number); // can directly add ints

    printf("number: %s\n", d_StringPeek(my_string));

    d_StringClear(my_string); // empty the string content

    float pi = 3.1415926535897932;
    d_StringAppendFloat(my_string, pi, 6); // can directly add floats

    printf("pi: %s\n", d_StringPeek(my_string)); // don't forget to destroy

    d_StringDestroy(my_string);
};
```

- `d_StringAppend(my_string, message, 0)` adds the char* to the string, 0 indicating the length is automatic, changing it to 1 will only add the first character.
- `d_StringClear(my_string)` returns the string to it's original empty state.
- `d_StringAppendInt(my_string, number)` adds the int to the string.
- `d_StringAppendFloat(my_string, pi, 6)` adds the float to the string, 6 indicating the decimal places to show


**Output:**
```sh
message: Hello World!
number: 42
pi: 3.141593
```

3. Format a complex message in my_string:

If you are building a complex string, appending over and over again is tiring; instead use `d_StringFormat`.

```c
int main( int argc, char* argv[] )
{
    dString_t* my_string =  d_StringInit(); // create the string

    char* name = "Gumby";
    int age = 74;
    float size = 0.5;
    char* object = "Eiffel Tower";

    d_StringFormat( // uses familiar printf formatting
        my_string,
        "My name is %s, I am %i years old and %f the size of the %s",
        name, age, size, object
    );

    printf("%s\n", d_StringPeek(my_string));

    d_StringDestroy(my_string); // don't forget to destroy
};
```

- `d_StringFormat(my_string, "...", name, age, size, object)` is the ergonomic way to format Daedalus strings. The append method as from example 2 would be much harder to read/maintain/extend as it would need many more lines.

**Output**:
```sh
My name is Gumby, I am 74 years old and 0.500000 the size of the Eiffel Tower
```

4. For Even more complex strings (HTML, for example) - use `d_StringTemplate`:

```c

```