# DUF Format Specification v1.0

**DUF (Daedalus Unified Format)** - Human-readable data serialization format for game configuration.

## Overview

DUF is a simple, human-friendly data format designed for game configuration files. It supports comments, multi-line strings, and nested structures without the complexity of YAML or verbosity of JSON.

**File extension:** `.duf`

---

## Syntax Rules

### Structure

A DUF file consists of **entries** (top-level sections):

```duf
@entry_name {
    key: value
}
```

### Entries

- Start with `@` followed by an identifier
- Followed by a table `{ }`
- Create a key in the root table

```duf
@player {
    name: "Hero"
}

@enemy {
    name: "Goblin"
}
```

### Tables

- Enclosed in `{ }`
- Contain key-value pairs
- Pairs separated by **newlines** (not commas)
- Keys must be identifiers
- Values separated from keys by `:`

```duf
stats: {
    strength: 10
    agility: 15
    intelligence: 20
}
```

**Empty tables:**

```duf
empty: {}
```

**IMPORTANT:** Tables must be multi-line. Inline syntax like `{key: val, key2: val2}` is **NOT** supported.

### Arrays

- Enclosed in `[ ]`
- Elements separated by **commas**
- Can contain any value type
- Mixed types allowed (but not recommended)

```duf
numbers: [1, 2, 3, 4, 5]
names: ["Alice", "Bob", "Charlie"]
flags: [true, false, true]
```

**Empty arrays:**

```duf
empty: []
```

**Array of tables:**

```duf
phases: [
    {
        threshold: 75
        ability: "enrage"
    },
    {
        threshold: 25
        ability: "final_form"
    }
]
```

Each table in the array must use multi-line format.

**Nested arrays:**

```duf
matrix: [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
]
```

### Strings

**Single-line** (with escape sequences):

```duf
text: "Hello, world!"
quote: "She said, \"Hello!\""
path: "C:\\data\\file.txt"
escape: "Tab:\t Newline:\n"
```

**Escape sequences:**
- `\"` - Double quote
- `\\` - Backslash
- `\n` - Newline
- `\t` - Tab

**Multi-line** (no escaping needed):

```duf
description: """
This is a multi-line string.
"Quotes" don't need escaping.
Formatting is preserved.
"""
```

- Opening and closing `"""` can be on same line as text or separate lines
- All characters between `"""` markers are preserved exactly
- No escape sequences processed

### Numbers

**Integers** (int64_t):

```duf
positive: 42
negative: -100
zero: 0
max_int: 9223372036854775807
min_int: -9223372036854775808
```

**Floats** (double):

```duf
pi: 3.14159
gravity: 9.81
small: 0.000001
negative: -2.5
```

**Rule:** Numbers containing `.` are parsed as floats. Numbers without `.` are parsed as integers.

**NOT SUPPORTED:** Scientific notation (e.g., `1.5e-10`)

### Booleans

Two keywords: `true` and `false` (lowercase only)

```duf
enabled: true
disabled: false
```

### Comments

Lines starting with `#` (or `#` after whitespace):

```duf
# Full line comment

@config {
    width: 1920  # Inline comment
    # height: 1080  # Commented out
}
```

- Everything from `#` to end of line is ignored
- No multi-line comments

### Identifiers

**Keys and entry names** must follow these rules:

- Start with letter (`a-z`, `A-Z`) or underscore (`_`)
- Contain only letters, digits (`0-9`), or underscores
- No hyphens, dots, or other special characters

**Valid:**

```duf
valid_key: 1
_private: 2
key123: 3
CamelCase: 4
CAPS_KEY: 5
```

**Invalid:**

```duf
123key: 1      # Can't start with digit
my-key: 2      # No hyphens
my.key: 3      # No dots
@key: 4        # No @ in identifiers
```

---

## Data Types

| Type | DUF Syntax | C Type | Example |
|------|------------|--------|---------|
| String | `"..."` | `const char*` | `"hello"` |
| String | `"""..."""` | `const char*` | `"""multi\nline"""` |
| Integer | `123` | `int64_t` | `42`, `-100` |
| Float | `1.5` | `double` | `3.14`, `-2.5` |
| Boolean | `true`/`false` | `bool` | `true`, `false` |
| Array | `[...]` | `dArray_t*` | `[1, 2, 3]` |
| Table | `{...}` | `dTable_t*` | `{key: value}` |

**No null type.** Use sentinel values or omit keys.

---

## Grammar

Formal grammar in EBNF:

```ebnf
document    ::= entry*
entry       ::= '@' IDENTIFIER table

table       ::= '{' pair* '}'
pair        ::= IDENTIFIER ':' value

array       ::= '[' (value (',' value)*)? ']'

value       ::= STRING
              | NUMBER
              | BOOLEAN
              | table
              | array

STRING      ::= '"' CHAR* '"'                  # Single-line
              | '"""' CHAR* '"""'              # Multi-line

NUMBER      ::= '-'? DIGIT+ ('.' DIGIT+)?      # Int or float

BOOLEAN     ::= 'true' | 'false'

IDENTIFIER  ::= (ALPHA | '_') (ALNUM | '_')*

COMMENT     ::= '#' CHAR* NEWLINE

CHAR        ::= any character
DIGIT       ::= [0-9]
ALPHA       ::= [a-zA-Z]
ALNUM       ::= [a-zA-Z0-9]
```

---

## Examples

### Simple Configuration

```duf
@graphics {
    width: 1920
    height: 1080
    fullscreen: true
}

@audio {
    master_volume: 1.0
    music_volume: 0.7
}
```

### Nested Structures

```duf
@player {
    name: "Hero"
    level: 5

    stats: {
        hp: 100
        mp: 50
        strength: 15
    }

    inventory: ["sword", "shield", "potion"]
}
```

### Array of Tables

```duf
@enemy {
    name: "Dragon"

    phases: [
        {
            threshold: 75
            ability: "fire_breath"
        },
        {
            threshold: 50
            ability: "flight"
        },
        {
            threshold: 25
            ability: "rage"
        }
    ]
}
```

### Complex Enemy Data

```duf
@glitch_hound {
    id: 999
    name: "Glitch Hound"
    hp: 1250
    is_boss: false
    multiplier: 1.75

    stats: {
        str: 12
        dex: 18
        int: 6
        luck: 14
    }

    resistances: {
        physical: 0.8
        fire: 1.2
        ice: 0.5
        electric: 1.5
    }

    abilities: [
        "byte_strike",
        "data_corruption",
        "memory_leak"
    ]

    loot_table: [
        {
            item: "scrap_metal"
            weight: 50
            min: 1
            max: 5
        },
        {
            item: "corrupted_chip"
            weight: 30
            min: 1
            max: 3
        }
    ]

    flavor_text: """
Feral programs that hunt in packs through corrupted memory sectors.
Their erratic behavior makes them unpredictable opponents.

Created from failed antivirus routines, they now serve no master.
    """
}
```

### Edge Cases

```duf
@edge_cases {
    # Numeric boundaries
    max_int: 9223372036854775807
    min_int: -9223372036854775808
    zero: 0
    negative: -42
    float_zero: 0.0
    small_float: 0.000001

    # String edge cases
    empty_string: ""
    single_char: "x"
    escaped: "Quote: \"Hi\" Backslash: \\ Tab:\t"

    # Empty collections
    empty_array: []
    empty_table: {}

    # Deeply nested
    complex: {
        level1: {
            level2: {
                level3: {
                    value: "deep"
                }
            }
        }
    }
}
```

---

## API Reference

### Parsing

```c
// Parse from file
dDUFValue_t* data = NULL;
dDUFError_t* err = d_DUFParseFile("config.duf", &data);
if (err != NULL) {
    printf("Error at %d:%d - %s\n",
           err->line, err->column, d_StringPeek(err->message));
    d_DUFErrorFree(err);
    return;
}

// Parse from string
const char* duf_string = "@test { value: 42 }";
err = d_DUFParseString(duf_string, &data);
```

### Querying

**Path syntax:**

- `"key"` - Top-level table key
- `"entry.key"` - Nested table
- `"entry.deep.nested"` - Multiple levels
- `"entry.array[0]"` - Array index (0-based)
- `"entry.array[2].key"` - Table in array

**Typed getters:**

```c
// All typed getters require fallback value
int64_t hp = d_DUFGetInt(data, "enemy.hp", 100);
double mult = d_DUFGetFloat(data, "enemy.multiplier", 1.0);
bool is_boss = d_DUFGetBool(data, "enemy.is_boss", false);
const char* name = d_DUFGetString(data, "enemy.name", "Unknown");
```

Fallback is returned when:
- Path doesn't exist
- Type mismatch
- Any error occurs

**Generic getter:**

```c
dDUFValue_t* value = d_DUFGet(data, "path.to.value");
if (value == NULL) {
    // Path doesn't exist
} else {
    // Check value->type
}
```

### Type Inspection

```c
typedef enum {
    D_DUF_NULL,     // Error state only
    D_DUF_BOOL,
    D_DUF_INT,      // int64_t
    D_DUF_FLOAT,    // double
    D_DUF_STRING,   // dString_t*
    D_DUF_ARRAY,    // dArray_t*
    D_DUF_TABLE     // dTable_t*
} dDUFType_t;

dDUFValue_t* val = d_DUFGet(data, "key");
switch (val->type) {
    case D_DUF_INT:
        printf("Integer: %lld\n", val->int_val);
        break;
    case D_DUF_STRING:
        printf("String: %s\n", d_StringPeek(val->string_val));
        break;
    // ...
}
```

### Direct Access

```c
// Table operations
dDUFValue_t* val = d_DUFTableGet(table, "key");
void d_DUFTableSet(table, "key", value);  // Transfers ownership
void d_DUFTableForEach(table, callback, user_data);

// Array operations
size_t len = d_DUFArrayLength(array);
dDUFValue_t* elem = d_DUFArrayGet(array, index);
```

### Creating Data

```c
// Create values
dDUFValue_t* root = d_DUFCreateTable();
dDUFValue_t* player = d_DUFCreateTable();

d_DUFTableSet(player, "name", d_DUFCreateString("Hero"));
d_DUFTableSet(player, "level", d_DUFCreateInt(5));
d_DUFTableSet(player, "alive", d_DUFCreateBool(true));

dDUFValue_t* items = d_DUFCreateArray();
dDUFValue_t* sword = d_DUFCreateString("sword");
d_ArrayAppend(items->array_val, &sword);

d_DUFTableSet(player, "items", items);
d_DUFTableSet(root, "player", player);
```

### Serialization

```c
// To string
dString_t* output = d_DUFToString(root);
printf("%s\n", d_StringPeek(output));
d_StringDestroy(output);

// To file
int result = d_DUFWriteFile(root, "output.duf");
if (result != 0) {
    printf("Write failed\n");
}
```

### Cleanup

```c
// Free entire tree (recursive)
d_DUFFree(data);

// Free error
d_DUFErrorFree(err);
```

---

## Error Handling

Parse errors include line and column:

```c
dDUFValue_t* data = NULL;
dDUFError_t* err = d_DUFParseFile("bad.duf", &data);

if (err != NULL) {
    printf("Parse error at line %d, column %d:\n",
           err->line, err->column);
    printf("  %s\n", d_StringPeek(err->message));
    d_DUFErrorFree(err);
}
```

**Common errors:**
- `"Unexpected character 'X'"` - Invalid character
- `"Expected token type N but got M"` - Syntax error
- `"Unexpected end of input"` - Incomplete file
- `"Failed to read file: X"` - File I/O error

---

## Comparison with Other Formats

### JSON vs DUF

**JSON:**
```json
{
  "player": {
    "name": "Hero",
    "hp": 100
  }
}
```

**DUF:**
```duf
@player {
    name: "Hero"
    hp: 100
}
```

**Differences:**
- DUF has comments, JSON doesn't
- DUF has multi-line strings, JSON uses `\n`
- DUF no commas in tables, JSON requires commas
- DUF uses `@name` for sections
- JSON has universal tooling

### TOML vs DUF

**TOML:**
```toml
[player]
name = "Hero"
hp = 100
```

**DUF:**
```duf
@player {
    name: "Hero"
    hp: 100
}
```

**Differences:**
- DUF uses `{}` for all tables
- DUF uses `:`, TOML uses `=`
- TOML has complex array-of-tables syntax
- DUF simpler to parse

---

## Limitations

### Not Supported

- **Scientific notation:** `1.5e-10` not supported
- **Inline table syntax:** `{key: val, key2: val2}` not supported
- **Hexadecimal numbers:** `0xFF` not supported
- **Null literal:** No `null` keyword
- **File includes:** No `@include` directive
- **References:** No cross-references between entries
- **Type annotations:** No schema or type hints
- **Date/time types:** Store as strings or integers

### Workarounds

**Scientific notation:**
```duf
# Use regular decimals
small: 0.0000000015
```

**Null values:**
```duf
# Omit key or use sentinel
name: ""      # Empty string sentinel
level: -1     # -1 as sentinel
```

**File includes:**
```c
// Parse multiple files and merge in code
d_DUFParseFile("base.duf", &base);
d_DUFParseFile("override.duf", &override);
// Merge tables in code
```

---

## Implementation Notes

- **Parser type:** Recursive descent (LL(1), single-pass)
- **Memory model:** Tree of `dDUFValue_t` heap-allocated nodes
- **String storage:** Daedalus `dString_t` (dynamic strings)
- **Tables:** Hash table (`dTable_t`) with string keys
- **Arrays:** Dynamic array (`dArray_t`) with pointer elements
- **Error recovery:** None (first error stops parsing)
- **Performance:** ~1000 entries/ms on typical hardware
- **Dependencies:** None (pure C, Daedalus library only)
- **Code size:** ~1600 lines total

---

## Best Practices

### Formatting

**Use consistent indentation (4 spaces recommended):**

```duf
@config {
    section: {
        subsection: {
            value: 42
        }
    }
}
```

**Group related data:**

```duf
@character {
    # Identity
    name: "Hero"
    class: "Warrior"

    # Stats
    hp: 100
    mp: 50
}
```

**Use comments to explain WHY, not WHAT:**

```duf
@boss {
    # High HP because final boss encounter
    hp: 10000

    # Enrage mechanic triggers at 25%
    enrage_threshold: 0.25
}
```

### Naming

**Consistent style (snake_case recommended):**

```duf
max_health: 100
move_speed: 5.0
is_friendly: true
```

**Descriptive names:**

```duf
# ✅ Good
player_max_health: 100
enemy_spawn_rate: 5.0

# ❌ Bad
pmh: 100
esr: 5.0
```

### Organization

**One concept per file:**
- `enemies/goblin.duf`
- `enemies/dragon.duf`
- `items/weapons.duf`

**Or by system:**
- `config/graphics.duf`
- `config/audio.duf`

---

## Version History

- **v1.0** (2025) - Initial specification
  - Core syntax: `@entry { key: value }`
  - Data types: string, int, float, bool, array, table
  - Comments with `#`
  - Multi-line strings with `"""`
  - Path queries with dot notation and `[]`

---

## Related Documentation

- [DUF Reference Guide](DUF_REFERENCE.md) - Quick reference and examples
- [ADR 03: DUF Design](../architecture/decisions/03-duf-unified-format.md) - Architecture decision
