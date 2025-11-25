# DUF Reference Guide

**Quick reference for the Daedalus Unified Format (DUF)**

> 📘 **New to DUF?** Start with the [Quick Start](#quick-start) section.
> 📚 **Full specification?** See [DUF_SPECIFICATION.md](DUF_SPECIFICATION.md).

## Table of Contents

- [Quick Start](#quick-start)
- [Syntax](#syntax)
- [Data Types](#data-types)
- [Common Patterns](#common-patterns)
- [Querying Data](#querying-data)
- [Troubleshooting](#troubleshooting)
- [FAQ](#faq)

---

## Quick Start

### Your First DUF File

`player.duf`:
```duf
@player {
    name: "Hero"
    level: 1
    hp: 100
    mp: 50
}
```

### Load and Query

```c
#include "Daedalus.h"

dDUFValue_t* data = NULL;
dDUFError_t* err = d_DUFParseFile("player.duf", &data);
if (err != NULL) {
    printf("Error: %s\n", d_StringPeek(err->message));
    d_DUFErrorFree(err);
    return;
}

const char* name = d_DUFGetString(data, "player.name", "Unknown");
int64_t hp = d_DUFGetInt(data, "player.hp", 100);

printf("%s - HP: %lld\n", name, hp);

d_DUFFree(data);
```

---

## Syntax

### Basic Structure

```duf
# Comments start with #

@entry_name {
    key: value
    another: 123
}
```

### Entries (Sections)

Top-level entries use `@name { }`:

```duf
@player {
    name: "Hero"
    level: 5
}

@enemy {
    name: "Goblin"
    hp: 50
}
```

### Tables

Tables use `{ }` with **newline-separated** entries (no commas):

```duf
@config {
    width: 1920
    height: 1080
    fullscreen: true
}
```

**Nested tables:**

```duf
@character {
    name: "Hero"
    stats: {
        str: 10
        dex: 15
        int: 20
    }
}
```

**IMPORTANT:** Tables must be multi-line. Inline syntax like `{key: value, key2: value2}` is **NOT** supported.

### Arrays

Arrays use `[ ]` with **comma-separated** elements:

```duf
@data {
    numbers: [1, 2, 3, 4, 5]
    names: ["Alice", "Bob", "Charlie"]
    flags: [true, false, true]
}
```

**Array of tables** (each table must be multi-line):

```duf
@enemies {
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
}
```

**Array of arrays:**

```duf
@data {
    matrix: [
        [1, 2, 3],
        [4, 5, 6],
        [7, 8, 9]
    ]
}
```

**Empty arrays:**

```duf
@data {
    empty: []
}
```

### Strings

**Single-line** with escape sequences:

```duf
@text {
    simple: "Hello, world!"
    quoted: "She said, \"Hello!\""
    path: "C:\\data\\file.txt"
    escaped: "Tab:\t Newline:\n"
}
```

**Multi-line** with `"""`:

```duf
@quest {
    description: """
This quest takes you deep into the forest.
You must find the ancient artifact.
Beware of the guardians!
    """
}
```

Multi-line strings preserve formatting exactly and don't need escape sequences.

### Numbers

**Integers:**

```duf
@values {
    positive: 42
    negative: -100
    zero: 0
    max: 9223372036854775807
}
```

**Floats** (must have decimal point):

```duf
@physics {
    gravity: 9.81
    pi: 3.14159
    small: 0.000001
    negative: -2.5
}
```

**Rule:** If it has `.`, it's a float. Otherwise, it's an integer.

**NOTE:** Scientific notation (e.g., `1.5e-10`) is **NOT** supported.

### Booleans

Lowercase `true` or `false`:

```duf
@flags {
    enabled: true
    disabled: false
}
```

### Comments

Lines starting with `#`:

```duf
# This is a comment

@config {
    width: 1920  # Inline comment works too
    # height: 1080  # This line is commented out
}
```

---

## Data Types

### Strings

| Type | Syntax | Use For |
|------|--------|---------|
| Single-line | `"text"` | Short text, paths, names |
| Multi-line | `"""text"""` | Descriptions, dialogue, code snippets |

**Escape sequences (single-line only):**
- `\"` - Quote
- `\\` - Backslash
- `\n` - Newline
- `\t` - Tab

**Example:**

```duf
@special_keys {
    _underscore: "starts with underscore"
    CAPS_KEY: "all caps"
    mixedCase: "camelCase"
    key_123: "ends with numbers"
}
```

### Numbers

| Type | C Type | Range | Example |
|------|--------|-------|---------|
| Integer | `int64_t` | -2^63 to 2^63-1 | `42`, `-100`, `0` |
| Float | `double` | IEEE 754 double | `3.14`, `-2.5`, `0.0` |

**Examples:**

```duf
@edge_cases {
    max_int: 9223372036854775807
    min_int: -9223372036854775808
    zero: 0
    negative: -42
    float_zero: 0.0
    small_float: 0.000001
    large_float: 999999.999999
}
```

### Booleans

Only `true` and `false` (lowercase):

```duf
@flags {
    bool_array: [true, false, true, false]
}
```

### Arrays

**Homogeneous (recommended):**

```duf
abilities: ["scan", "alert", "lockdown"]
values: [0, 1, 2, 3, 4, 5]
```

**Heterogeneous (allowed):**

```duf
mixed: ["text", 123, true, 4.5]
```

**Empty:**

```duf
empty_array: []
```

### Tables

**Simple:**

```duf
stats: {
    str: 12
    dex: 18
    int: 6
}
```

**Empty:**

```duf
empty_table: {}
```

**Deeply nested:**

```duf
complex: {
    level1: {
        level2: {
            level3: {
                deep_value: "nested"
                deep_array: [1, 2, 3]
            }
        }
    }
}
```

---

## Common Patterns

### Enemy/NPC Configuration

```duf
@didact {
    id: 1
    name: "Didact"
    hp: 500
    is_boss: false
    multiplier: 1.5
    abilities: ["the_house_remembers", "irregularity_detected", "system_override"]
    image_path: "resources/enemies/didact.png"

    description: """
The Didact is a rogue AI fragment that monitors system integrity.
It becomes hostile when detecting unauthorized access patterns.
    """
}
```

### Complex Enemy with Nested Data

```duf
@daemon {
    id: 2
    name: "Daemon"
    hp: 5000
    is_boss: true
    multiplier: 2.0
    abilities: ["consume", "corrupt", "cascade_failure"]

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

    description: """
A corrupted core process that has gained sentience.
Extremely dangerous and capable of cascading system failures.
    """
}
```

### Item/Loot Configuration

```duf
@realistic_enemy {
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
        },
        {
            item: "pristine_core"
            weight: 5
            min: 1
            max: 1
        }
    ]
}
```

### Stats and Resistances

```duf
@character {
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
}
```

### AI Behavior

```duf
@enemy {
    ai_behavior: {
        aggro_range: 15.5
        flee_threshold: 0.2
        pack_size: 3
        tactical: false
    }

    spawn_conditions: {
        min_level: 10
        zones: ["digital_wasteland", "corrupted_sector", "debug_hell"]
        time_of_day: "any"
    }
}
```

### Configuration Files

```duf
@graphics {
    resolution: {
        width: 1920
        height: 1080
    }
    fullscreen: true
    vsync: true
}

@audio {
    master_volume: 1.0
    music_volume: 0.7
    sfx_volume: 0.8
}
```

---

## Querying Data

### Path Syntax

| Path | Meaning |
|------|---------|
| `"key"` | Top-level key |
| `"entry.key"` | Nested table |
| `"entry.deep.nested"` | Multiple levels |
| `"entry.array[0]"` | Array index |
| `"entry.array[2].key"` | Table in array |

### Query Functions

**Generic access:**

```c
dDUFValue_t* value = d_DUFGet(root, "path.to.value");
```

**Typed access with fallbacks:**

```c
int64_t hp = d_DUFGetInt(root, "enemy.hp", 100);
double mult = d_DUFGetFloat(root, "enemy.multiplier", 1.0);
bool is_boss = d_DUFGetBool(root, "enemy.is_boss", false);
const char* name = d_DUFGetString(root, "enemy.name", "Unknown");
```

### Examples

**Load enemy data:**

```c
dDUFValue_t* data = NULL;
d_DUFParseFile("enemies.duf", &data);

// Simple values
int64_t hp = d_DUFGetInt(data, "didact.hp", 100);
bool is_boss = d_DUFGetBool(data, "didact.is_boss", false);
const char* name = d_DUFGetString(data, "didact.name", "Enemy");

// Array access
const char* ability = d_DUFGetString(data, "didact.abilities[0]", "");

// Nested table access
int64_t threshold = d_DUFGetInt(data, "daemon.phases[0].threshold", 0);

d_DUFFree(data);
```

**Iterate over array:**

```c
dDUFValue_t* abilities = d_DUFGet(data, "didact.abilities");
if (abilities != NULL && abilities->type == D_DUF_ARRAY) {
    size_t count = d_DUFArrayLength(abilities);
    for (size_t i = 0; i < count; i++) {
        dDUFValue_t* item = d_DUFArrayGet(abilities, i);
        if (item->type == D_DUF_STRING) {
            printf("Ability: %s\n", d_StringPeek(item->string_val));
        }
    }
}
```

**Iterate over table:**

```c
void print_stat(const char* key, dDUFValue_t* val, void* ctx) {
    if (val->type == D_DUF_INT) {
        printf("%s: %lld\n", key, val->int_val);
    }
}

dDUFValue_t* stats = d_DUFGet(data, "character.stats");
if (stats != NULL && stats->type == D_DUF_TABLE) {
    d_DUFTableForEach(stats, print_stat, NULL);
}
```

### Type Conversion

**Automatic int → float:**

```c
// If value is int, automatically converts to float
double value = d_DUFGetFloat(data, "enemy.hp", 0.0);  // Works even if hp is integer
```

**No other automatic conversions.**

---

## Troubleshooting

### Parse Errors

**Always check for errors:**

```c
dDUFValue_t* data = NULL;
dDUFError_t* err = d_DUFParseFile("config.duf", &data);
if (err != NULL) {
    printf("Parse error at %d:%d - %s\n",
           err->line, err->column, d_StringPeek(err->message));
    d_DUFErrorFree(err);
    return;
}
```

### Common Mistakes

**❌ Inline table syntax:**

```duf
# WRONG - not supported
items: [{id: 1, name: "Sword"}, {id: 2, name: "Shield"}]
```

**✅ Correct:**

```duf
items: [
    {
        id: 1
        name: "Sword"
    },
    {
        id: 2
        name: "Shield"
    }
]
```

**❌ Commas in tables:**

```duf
# WRONG
@config {
    key1: "value1",
    key2: "value2",
}
```

**✅ Correct:**

```duf
@config {
    key1: "value1"
    key2: "value2"
}
```

**❌ Scientific notation:**

```duf
# NOT SUPPORTED
small: 1.5e-10
```

**✅ Use regular decimals:**

```duf
small: 0.0000000015
```

**❌ Trailing commas in arrays:**

```duf
# WRONG
items: [1, 2, 3,]
```

**✅ Correct:**

```duf
items: [1, 2, 3]
```

### Debugging

**Inspect value type:**

```c
dDUFValue_t* val = d_DUFGet(data, "path");
if (val == NULL) {
    printf("Path doesn't exist\n");
} else {
    printf("Type: %d\n", val->type);
    // 0=NULL, 1=BOOL, 2=INT, 3=FLOAT, 4=STRING, 5=ARRAY, 6=TABLE
}
```

**Serialize to see structure:**

```c
dString_t* output = d_DUFToString(data);
printf("%s\n", d_StringPeek(output));
d_StringDestroy(output);
```

### Memory Management

**Always free:**

```c
dDUFValue_t* data = NULL;
d_DUFParseFile("file.duf", &data);

// ... use data ...

d_DUFFree(data);  // Frees entire tree
```

**Free errors:**

```c
dDUFError_t* err = d_DUFParseFile("file.duf", &data);
if (err != NULL) {
    d_DUFErrorFree(err);
}
```

---

## FAQ

### Q: Can I write tables on one line?

**A:** No. All tables must be multi-line format:

```duf
# ✅ Correct
config: {
    width: 1920
    height: 1080
}

# ❌ Wrong - not supported
config: {width: 1920, height: 1080}
```

### Q: Do I need commas in tables?

**A:** No. Table entries are newline-separated (no commas).

### Q: Do I need commas in arrays?

**A:** Yes. Array elements are comma-separated.

### Q: Can I have trailing commas?

**A:** No. Trailing commas are not allowed in arrays.

### Q: Is scientific notation supported?

**A:** No. Use regular decimal notation instead.

### Q: Are keys case-sensitive?

**A:** Yes. `name` and `Name` are different keys.

### Q: What characters are allowed in keys?

**A:** Letters, numbers, underscores. Must start with letter or underscore.

```duf
# ✅ Valid
valid_key: 1
_private: 2
key123: 3
CamelCase: 4

# ❌ Invalid
123key: 1      # Can't start with number
my-key: 2      # No hyphens
my.key: 3      # No dots
```

### Q: Can I use Unicode in strings?

**A:** Yes, in string values. Not in keys.

```duf
# ✅ OK
greeting: "¡Hola! 你好"

# ❌ Not OK
你好: "value"  # Keys must be ASCII
```

### Q: How do I represent null?

**A:** DUF has no null literal. Use sentinel values or omit the key:

```duf
@player {
    name: ""      # Empty string as sentinel
    level: -1     # -1 as sentinel
    # gold key omitted entirely
}
```

### Q: Can I include other DUF files?

**A:** Not currently. Parse multiple files and merge in code.

### Q: How do I handle Windows paths?

**A:** Escape backslashes or use forward slashes:

```duf
@paths {
    path1: "C:\\data\\file.txt"   # Escaped backslashes
    path2: "C:/data/file.txt"     # Forward slashes (works on Windows)
}
```

### Q: What happens with duplicate keys?

**A:** Last value wins (hash table behavior):

```duf
@test {
    key: "first"
    key: "second"  # Overwrites first
}
# Result: key = "second"
```

### Q: How big can DUF files be?

**A:** Tested up to 10,000+ entries. Limited by available memory.

### Q: Can I add metadata?

**A:** Use a naming convention:

```duf
@player {
    _meta: {
        version: 1
        type: "player_data"
    }
    name: "Hero"
    level: 5
}
```

---

## Best Practices

### Formatting

**4-space indentation:**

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

    # Equipment
    weapon: "Sword"
}
```

**Use comments:**

```duf
@boss {
    # High HP because final boss
    hp: 10000

    # Enrage at 25% health
    enrage_threshold: 0.25
}
```

### Naming

**snake_case recommended:**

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
- `items/armor.duf`

**Or by system:**

- `config/graphics.duf`
- `config/audio.duf`
- `config/controls.duf`

---

## Quick Reference

```duf
# SYNTAX SUMMARY

# Comments
# This is a comment

# Entries (top-level)
@entry_name {
    key: value
}

# Tables (newline-separated, no commas)
table: {
    key1: "value1"
    key2: "value2"
}

# Arrays (comma-separated)
array: [1, 2, 3]

# Strings
single: "text with \"escapes\""
multi: """
Multiple
lines
"""

# Numbers
integer: 42
float: 3.14

# Booleans
flag: true

# Paths
"entry.key"              → table key
"entry.array[0]"         → array index
"entry.nested.deep"      → deep nesting
```

---

## Related Docs

- [DUF Specification](DUF_SPECIFICATION.md) - Complete format spec
- [ADR 03: DUF Design](../architecture/decisions/03-duf-unified-format.md) - Architecture decision
- [DUF Investigation](../architecture/documents/DUF_INVESTIGATION.md) - Technical deep dive
