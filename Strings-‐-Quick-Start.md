**Watch the full walkthrough:** [Daedalus Strings Quick Start on NorthTube](https://northtube.ca/w/fCeF4SiUZCpR2VJSvS7ZgQ)

A complete 8-minute walkthrough of setting up and using Daedalus Strings, hosted on NorthTube.

<img width="1183" height="772" alt="image" src="https://github.com/user-attachments/assets/84aed427-4819-4bcf-8993-f61b76858c18" />

## Introduction

Working with strings in C can be frustrating. Buffer overflows, manual memory management, tedious concatenation - it's easy to make mistakes and hard to write clean code.

**Daedalus Strings** makes string manipulation in C feel natural and safe. Inspired by Python's string handling, Daedalus provides dynamic strings that grow automatically, support formatting and templates, and handle memory for you (as long as you remember to clean up).

**Perfect for:**
- CLI tools and output formatting
- Building HTML, JSON, or XML dynamically
- Log message construction
- Learning C without string manipulation headaches
- Any project where manual buffer management is tedious

**Not ideal for:**
- Kernel development or embedded systems with strict memory constraints
- Performance-critical code where every allocation matters
- Projects that can't use dynamic memory

## Why use Daedalus Strings?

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
int main( int argc, char* argv[] )
{
    dString_t* my_string =  d_StringInit(); // create the string

    char* html_template = // Define template with placeholders
        "<div class='user-card'>\n"
        "  <h2>{name}</h2>\n"
        "  <p>Age: {age}</p>\n"
        "  <p>Location: {location}</p>\n"
        "</div>";

    // Create parallel arrays of keys and values
    const char* keys[] = {"name", "age", "location"};
    const char* values[] = {"Gumby", "74", "Paris, France"};
    int count = 3;

    d_StringTemplate(my_string, html_template, keys, values, count);

    printf("%s\n", d_StringPeek(my_string));

    d_StringDestroy(my_string); // don't forget to destroy
};
```

- `d_StringTemplate(my_string, html_template, keys, values, count)` replaces all the {key} placeholders with their corresponding value.

5. Slice the string, like in Python:

When you need to extract portions of a string, use `d_StringSlice` which supports Python-style indexing including negative indices.
```c
int main( int argc, char* argv[] )
{
    dString_t* my_string = d_StringInit();
    
    char* text = "Hello, World!";
    
    // Get first 5 characters
    d_StringSlice(my_string, text, 0, 5);
    printf("%s\n", d_StringPeek(my_string)); // "Hello"
    d_StringClear(my_string);
    
    // Get everything - pass strlen or large number
    d_StringSlice(my_string, text, 0, strlen(text));
    printf("%s\n", d_StringPeek(my_string)); // "Hello, World!"
    d_StringClear(my_string);
    
    // Exclude last character (like Python's [:-1])
    d_StringSlice(my_string, text, 0, -1);
    printf("%s\n", d_StringPeek(my_string)); // "Hello, World"
    d_StringClear(my_string);
    
    // Get last 6 characters, excluding the very last
    d_StringSlice(my_string, text, -6, -1);
    printf("%s\n", d_StringPeek(my_string)); // "World"
    d_StringClear(my_string);
    
    // Exclude last 2 characters
    d_StringSlice(my_string, text, 0, -2);
    printf("%s\n", d_StringPeek(my_string)); // "Hello, Worl"
    
    d_StringDestroy(my_string);
}
```

- `d_StringSlice(my_string, text, start, end)` extracts a substring from `text` starting at index `start` up to (but not including) index `end`
- **Negative indices** count from the end: `-1` is the last character position, `-2` is second-to-last, etc.
- **Python semantics:** `end = -1` means "up to but not including the last character" (excludes `!` in "Hello, World!")
- To slice to the end: use `strlen(text)` or a large number like `9999`
- Indices are automatically clamped to valid ranges, so out-of-bounds values won't crash

**Output:**
```
Hello
Hello, World!
Hello, World
World
Hello, Worl
```

---

**Remember:** The most important function is `d_StringDestroy()` - always clean up your strings to avoid memory leaks!

Happy coding! 🎯