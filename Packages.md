# Packages (`girzu` and `pilno`)

`jbocc` supports package namespaces using two official Lojban gismu, each placed on its own statement/line alone. See [Example-package](Example-package).

## Syntax

| Statement | Meaning |
|---|---|
| `girzu .my .cool .shit.` | Sets the active package prefix for following definitions (`stura`, `fancu`). **Always overrides** any previous `girzu` completely (never appends or nests). |
| `girzu .` | Resets the active package prefix back to **global**. |
| `pilno .my .cool .shit.` | Imports a package by its **fully qualified** path so its structs and functions can be referenced without repeating the prefix. |

URL-style package paths (such as `girzu .github.com/user/repo.`) are also accepted and normalized to dotted segments.

## Name Resolution Order

When referencing a dotted name `N` (struct types in `cnino`, `vasru`, `pe`, `pamei`, or function calls):

1. **Exact match** (fully qualified or global): `N`
2. **Current package relative**: `<current girzu> N` (e.g., inside `girzu .my .cool`, `.shit .apple` resolves to `.my .cool .shit .apple`)
3. **Active `pilno` imports** (most recent first): `<pilno path> N` (e.g., after `pilno .my .cool .shit`, `.apple` resolves to `.my .cool .shit .apple`)

Method names declared with `pe` are attached directly to their receiver type and are not prefixed by `girzu` (the receiver type itself is resolved using the rules above).

## Example

```text
girzu .my .cool .shit.
stura .apple
    ckaji .weight klesi du f64.
fanmo stura.

girzu .my .cool.
cnino .shit .apple relApple.      # relative to .my .cool

girzu .
cnino .my .cool .shit .apple fq.  # fully qualified from global

pilno .my .cool .shit.
cnino .apple imported.            # resolved via pilno
```
