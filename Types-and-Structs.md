# Types and Structs

`jbocc` enforces a formal static type system with fixed bit-sized numeric types, checked conversions, and named structs with template composition. See [Example-overloading](Example-overloading) and [Example-struct](Example-struct).

## Formal Type System

Defined in `include/types.h` and `src/types.c`:

| Canonical Type | Aliases | Range / Notes |
|---|---|---|
| `i8` | — | Signed integer, `-128..127` |
| `i16` | — | Signed integer, `-32768..32767` |
| `i32` | — | Signed 32-bit integer |
| `i64` | `int` | Signed integer (`trunc(in) == in`) |
| `u8` | — | Unsigned integer, `0..255` |
| `u16` | — | Unsigned integer, `0..65535` |
| `u32` | — | Unsigned 32-bit integer |
| `u64` | `uint` | Non-negative integer |
| `f32` | `float` | Single-precision float (cast via `(float)in`) |
| `f64` | `double`, `namcu`, `number`, `numbers` | Double-precision float |
| `jetnu` | `bool`, `bools`, `boolean`, `booleans` | Boolean (`> 0` is true) |
| `lerfu` | `string`, `strings`, `text` | *(v0.6.0)* Predefined struct `.lerfu` backed by a compile-time arena pointer (`ptr`, `len`, `cap`). Bare scalar `lerfu` is rejected in `stura` fields. |
| `noda` | `void`, `none` | Void / no return value |

> **v0.6.0 Redesign:** Only numbers (`i8..i64`, `u8..u64`, `f32`, `f64`/`namcu`, plus `u8`-backed `jetnu`) are primitives. Strings are represented by the **predefined struct `.lerfu`** (`ptr: u64`, `len: u64`, `cap: u64`), backed by a compile-time managed memory arena (`src/arena.c`, base address `0x10000`). See [Example-types](Example-types).

## Resizing Methods on Sized Types *(v0.6.0)*

Every sized type (`.lerfu` strings and `cnino liste` arrays) exposes bolted-on arena resizing methods callable via `gasnu ... fi <obj>`:

| Method | Kind | Behavior |
|---|---|---|
| `.grow(delta)` / `.jmina(delta)` | Incremental | Add/subtract `delta` elements/bytes from `len` (clamped at `0`). |
| `.resize(new_len)` / `.zmadu(new_len)` | Bulk length | Set `len` directly to `new_len`, reallocating arena capacity as needed. |
| `.reserve(new_cap)` | Bulk capacity | Pre-allocate arena capacity without changing `len`. |
| `.len()` | Getter | Returns current `len` (`u64`). |
| `.cap()` | Getter | Returns current allocated `cap` (`u64`). |
| `.ptr()` | Getter | Returns real arena byte address (`u64`). |
| `.at(idx)` | Getter (`.lerfu`) | Returns the `u8` byte at index `idx`. |

Structs are first-class types in nested struct fields (`ckaji .pos klesi du .pos.`, `ckaji .name klesi du .lerfu.`), array element types (`cnino liste pts vasru 4 .point.`), and all `fancu` return types.

- Typed variable declarations: `u8 b = 200.`
- Assigning a boolean to a numeric type is a compile error (`type mismatch: cannot assign boolean to numeric type`).
- Out-of-range values, non-integers for integer types, and non-finite floats are static compile errors.
- Formal types also apply to function return types, typed `cnino liste` arrays, struct fields, and `pamei` operator overloads.

## Structs (`stura`)

Named structs use Lojban **`stura`** (*struct*) with the same multi-word dotted naming convention as `fancu` (no parameter list or function body), closed by **`fanmo stura`**.

```text
stura .pos
    ckaji .x klesi du f64.
    ckaji .y klesi du f64.
fanmo stura.

stura .named
    ckaji .label klesi du .lerfu.
fanmo stura.
```

### Explicit Field Declarations & Deferred Types *(RFC-012)*

Legacy `<field>: <type>.` declarations are **hard-deprecated** (compile error). Every field uses `ckaji .<name>` (`field .<name>`) with attributes in any order:

- **`klesi du <type>`** (`type is <type>`) — **required**. Accepts concrete types, `gunma(T1, T2)` (`union(T1, T2)`), or `fanta pe T1 ja T2` (`optional of T1 or T2`).
- **`censa du <value>`** (`default is <value>`) — optional. Counts as initialization and permanently resolves deferred types at construction (e.g. `0 mei i32` / `0 as i32`).
- **`binxo du <bool>`** (`mutable is <bool>`) — defaults to `true`. If `false` and no default is given, allows one initialization write then rejects all further writes.
- **`facki du <bool>`** (`observable is <bool>`) — defaults to `true`. If `false`, blocks both external reads and external writes outside struct methods using `sevzi`/`self`.
- **`.assigned.type`** introspection reports the unresolved union descriptor, `noda`/`nothing` for an unresolved optional, or the permanently locked concrete type.

### Template Composition (`vasru`)

Structs may include fields from **zero, one, or multiple** template structs via `vasru`:

```text
stura .point vasru .pos
    ckaji .z klesi du f64.
fanmo stura.

stura .vec vasru .pos, .named
    ckaji .z klesi du f64.
fanmo stura.
```

### Instantiation & Field Access

- Create an instance with `cnino .dotted .name <instance>.`
- Fields default to `0` (numeric), `false` (`jetnu`), or `""` (`lerfu`).
- Field assignments (`p.x = 1.5.`) are statically type- and range-checked.
- Fields accept any formal type (`i8..i64`, `u8..u64`, `f32`, `f64`, `namcu`, `jetnu`, `lerfu`).
- Structs fully support `pamei` operator overloading (binary and unary, taking and returning structs or primitives) and `pe` / `gasnu ... fi` methods with `vasru` template inheritance (v0.5.1). See [Functions and Operator Overloading](Functions-and-Operator-Overloading).

### Limits

| Limit | Value |
|---|---|
| Struct definitions | Up to 64 |
| Fields per struct | Up to 32 |
| Struct instances | Up to 128 |
