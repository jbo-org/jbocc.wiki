> [Examples Index](Examples) · [Types and Structs](Types-and-Structs) · [Collections](Collections)

# Arena-Backed Types & Resizing (`v0.6.0`)

Demonstrates the redesigned **v0.6.0** type system:

- **Only numbers** (`i8..i64`, `u8..u64`, `f32`, `f64`/`namcu`, plus `u8`-backed `jetnu`) are primitives.
- **Strings are the predefined struct `.lerfu`** backed by a compile-time arena pointer (`ptr`, `len`, `cap`).
- **Sized types** (`.lerfu` strings and `cnino liste` arrays) expose built-in resizing methods:
  - Incremental: `.grow(delta)` / `.jmina(delta)`
  - Bulk length: `.resize(new_len)` / `.zmadu(new_len)`
  - Bulk capacity: `.reserve(new_cap)`
  - Inspection: `.len()`, `.cap()`, `.ptr()`, and `.at(idx)` (on `.lerfu`)
- **First-class structs** work as nested fields (`pos: .pos`, `name: .lerfu`), array elements (`cnino liste swarm vasru 3 .entity`), and function return types.

## Run

```sh
jbocc --run types.jbo
```

## Source (`types.jbo`)

```text
# v0.6.0: Numeric-only primitives, arena-backed .lerfu string struct,
# and incremental/bulk resizing methods on sized types.

# Predefined string struct .lerfu (ptr, len, cap backed by compile-time arena)
cnino .lerfu msg.
msg = lu coi ro do li'u.
msg.
gasnu .len() fi msg.
gasnu .at(0) fi msg.
gasnu .ptr() fi msg > 0.

# Bulk reserve & resize, incremental grow
gasnu .reserve(64) fi msg.
gasnu .cap() fi msg.
gasnu .grow(4) fi msg.
gasnu .len() fi msg.
gasnu .resize(5) fi msg.
gasnu .len() fi msg.

# Arena-backed array resizing
cnino liste nums vasru 4 f64.
gasnu .len() fi nums.
gasnu .grow(2) fi nums.
gasnu .resize(10) fi nums.
gasnu .reserve(32) fi nums.
gasnu .ptr() fi nums > 0.

# Structs as nested fields and arrays of structs
stura .pos
    x: f64.
    y: f64.
fanmo stura.

stura .entity
    pos: .pos.
    name: .lerfu.
fanmo stura.

cnino liste swarm vasru 3 .entity.
gasnu .len() fi swarm.
gasnu .grow(5) fi swarm.
```

## Makefile

```makefile
JBOCC ?= ../../build/jbocc

all:
	$(JBOCC) types.jbo -o types

run:
	$(JBOCC) --run types.jbo

asm:
	$(JBOCC) -S types.jbo -o types.S

run-wasm:
	$(JBOCC) --wasm types.wasm types.jbo
	node ../run.mjs types.wasm

clean:
	rm -f types types.S types.o types.wasm
```
