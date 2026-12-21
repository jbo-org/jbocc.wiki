# Collections

`jbocc` provides three compile-time collection types: homogeneous **arrays**, heterogeneous **lists**, and heterogeneous **maps**.

## Summary Comparison

| Collection | Keyword | Element Types | Indexing | Max Size |
|---|---|---|---|---|
| **Array** | `cnino liste <name> [vasru <n>] <type>` | Single (homogeneous) | Integer `0..n-1` | 4,096 |
| **List** | `cnino porsi <name> [vasru <n>]` | Mixed (heterogeneous) | Integer (auto-grows) | 4,096 |
| **Map** | `cnino mapti <name>` | Mixed keys & mixed values | Any type (`namcu`, `jetnu`, `lerfu`) | 4,096 entries |

All three support `klani <name>.` to print the length / entry count.

## Arrays (`cnino liste`)

See [Example-array](Example-array).

- `cnino liste <name> [vasru <n>] <type>.` — declare a homogeneous array
- `<name>[i] = <value>.` — assign element `i` (type- and bounds-checked at compile time)
- `<name>[i].` — read/print element `i` (`namcu`/`jetnu` elements may be used in expressions)
- `klani <name>.` — print length

Supported element types:

- `lerfu` (`string`, `strings`, `text`) — default `""`
- `namcu` (`number`, `numbers`, `int`, `ints`, `float`, `floats`) — default `0`
- `jetnu` (`bool`, `bools`, `boolean`, `booleans`) — default `false`

```text
cnino liste foo vasru 12 lerfu.
foo[0] = lu hello world li'u.
klani foo.
foo[0].
```

Limits: size `<n>` in `0..4096`; up to **128** arrays per program. Out-of-bounds indices or type mismatches are compile errors.

Since **v0.6.0**, `cnino liste` arrays also accept struct element types (`cnino liste swarm vasru 3 .entity.`), are backed by a real compile-time arena pointer, and support resizing via `gasnu .grow(d) fi arr.`, `gasnu .resize(n) fi arr.`, `gasnu .reserve(n) fi arr.`, `gasnu .extend(other) fi arr.` (or `do .extend(other) to arr.` — matching element types enforced), `gasnu .len() fi arr.`, `gasnu .cap() fi arr.`, and `gasnu .ptr() fi arr.`. See [Types and Structs](Types-and-Structs) and [Example-types](Example-types).

## Lists (`cnino porsi`)

See [Example-list](Example-list).

- `cnino porsi <name>.` (optional `vasru <n>`) — declare a heterogeneous dynamic list
- `jmina <name> <value>.` — append a value of any type
- `<name>[i] = <value>.` — assign any type at index `i` (auto-grows up to 4,096 slots)
- `<name>[i].` — read/print element `i` (numeric/Boolean elements may be used in expressions)
- `klani <name>.` — print list length

Strings, numbers, and Booleans may be freely mixed across numeric indices.

## Maps (`cnino mapti`)

See [Example-map](Example-map).

- `cnino mapti <name>.` — declare a new empty heterogeneous key-value map
- `<name>[<key>] = <value>.` — insert or update an entry (up to 4,096 entries)
- `<name>[<key>].` — look up and print value (numeric/Boolean values may be used in expressions)
- `klani <name>.` — print entry count

Keys are matched by **both type and value**, so `1`, `true`, and `"1"` are three distinct keys.
