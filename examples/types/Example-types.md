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
- **First-class structs** work as nested fields (`ckaji .pos klesi du .pos.`, `ckaji .name klesi du .lerfu.`), array elements (`cnino liste swarm vasru 3 .entity`), and function return types.

## Run

```sh
jbocc --run types.jbo
```

## Source (`types.jbo`)

```jbo
# v0.6.0: Numeric-only primitives, arena-backed .lerfu string struct,
# and incremental/bulk resizing methods on sized types.

# Predefined string struct .lerfu (ptr, len, cap backed by compile-time arena)
cnino .lerfu msg.
msg = "coi ro do".
msg.
gasnu .len fi msg.
gasnu .at be 0 fi msg.
gasnu .ptr fi msg > 0.

# Bulk reserve & resize, incremental grow
gasnu .reserve be 64 fi msg.
gasnu .cap fi msg.
gasnu .grow be 4 fi msg.
gasnu .len fi msg.
gasnu .resize be 5 fi msg.
gasnu .len fi msg.

# Arena-backed array resizing
cnino liste nums vasru 4 f64.
gasnu .len fi nums.
gasnu .grow be 2 fi nums.
gasnu .resize be 10 fi nums.
gasnu .reserve be 32 fi nums.
gasnu .ptr fi nums > 0.

# Structs as nested fields and arrays of structs
stura .pos
    ckaji .x klesi du f64.
    ckaji .y klesi du f64.
fanmo stura.

stura .entity
    ckaji .pos klesi du .pos.
    ckaji .name klesi du .lerfu.
fanmo stura.

cnino liste swarm vasru 3 .entity.
gasnu .len fi swarm.
gasnu .grow be 5 fi swarm.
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
