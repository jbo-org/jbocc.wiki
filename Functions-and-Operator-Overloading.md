# Functions and Operator Overloading

`jbocc` supports user-defined compile-time functions with `fancu ... gasnu ... fanmo fancu` and operator overloading with `pamei ... gasnu ... fanmo pamei`. See [Example-functions](Example-functions) and [Example-overloading](Example-overloading).

## Function Definitions (`fancu`)

```text
fancu .square(x) namcu gasnu
    xruti x ** 2.
fanmo fancu.

fancu .sum .of .squares(a, b) namcu gasnu
    first = .square(a).
    second = .square(b).
    xruti first + second.
fanmo fancu.

.sum .of .squares(3, 4).
# 25
```

Because markers delimit the header and body, definitions and calls also work on a single line:

```text
fancu .square(x) namcu gasnu xruti x**2. fanmo fancu. .square(7).
```

### Dotted Function Names

- Each segment begins with a dot (`.`) followed by a letter or underscore, then letters, digits, or underscores.
- Whitespace separates segments, forming a single identifier (e.g., `.sum .of .squares`).
- Identifiers are **case-insensitive**.
- Functions must be defined before they are called.
- Calls **always** include parentheses, even with zero arguments (e.g., `.init()`).
- Arguments evaluate left to right.

### Return Types & `xruti`

Every function header **must declare a return type** before `gasnu`:

| Return Type | Behavior |
|---|---|
| `namcu` (or `f64`, `i8..i64`, `u8..u64`, `f32`) | Returns a numeric value |
| `jetnu` (`bool`) | Returns a Boolean (numbers coerced via `> 0`) |
| `lerfu` (`string`) | Returns a string |
| `noda` (`void`) | Returns nothing; cannot use `xruti <expr>` |
| `.struct .name` | Returns a struct instance |

- Non-`noda` functions must return a value explicitly using `xruti <expr>`.
- `fanmo fancu` (two words) closes the function. Bare `fanmo` is not valid.
- Function bodies cannot contain nested declarations, bridi, or print statements.

### Lexical Scoping & Closures

- Parameters and local assignments belong to each invocation.
- Free variables resolve through the definition's lexical environment, including later updates to the same binding.
- Caller local variables cannot shadow a function's captured bindings.
- Updating an inherited variable inside a function or `tu'e` block creates a local copy, preserving the outer value.

### Limits

- Up to **16** parameters per function.
- Up to **256** visible functions.
- Up to **4,096** body expressions.
- Up to **64** expression/call nesting levels.
- Up to **65,536** evaluated calls per compilation.

## Operator Overloading (`pamei`)

Any binary or unary operator can be overloaded for any combination of formal types (including structs) using `pamei ... gasnu ... fanmo pamei`. An explicit return type and `xruti` return statement are required.

### Binary Overload

```text
pamei (x: i32) + (y: i32) i32 gasnu
    xruti x * 10 + y.
fanmo pamei.
```

### Unary Overload

```text
pamei -(v: i32) i32 gasnu
    xruti 0 - v * 2.
fanmo pamei.
```

### Struct Operator Overloads

```text
pamei (a: .vec) + (b: .vec) .vec gasnu
    cnino .vec res.
    res.x = a.x + b.x.
    res.y = a.y + b.y.
    res.z = a.z + b.z.
    xruti res.
fanmo pamei.

pamei (a: .vec) == (b: .vec) jetnu gasnu
    xruti (a.x == b.x) && (a.y == b.y) && (a.z == b.z).
fanmo pamei.
```

See [Types and Structs](Types-and-Structs) for struct definitions and template composition.
