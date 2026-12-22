> [Examples Index](Examples) · [Packages](Packages) · [Types and Structs](Types-and-Structs)

# Packages (`girzu` and `pilno`)

Demonstrates package namespaces and imports using official Lojban gismu:

- **`girzu <path>`** (*group / package*) — sets the package prefix for all following definitions (`stura`, `fancu`). Always overrides any previous `girzu` completely (never appends).
- **`girzu .`** — resets the current package prefix back to global.
- **`pilno <full_path>`** (*use*) — imports a package by its **fully qualified** path so its structs and functions can be referenced without repeating the prefix.

Code in a parent package (e.g. `girzu .my .cool`) can reference child-package items relatively (`.shit .apple`), or import them with the full path (`pilno .my .cool .shit`) to refer to `.apple` directly.

## Run

```sh
jbocc --run package.jbo
```

Expected output:

```text
150
200
175
350
```

## Source (`package.jbo`)

```jbo
girzu .my .cool .shit.

stura .apple
    ckaji .weight klesi du f64.
fanmo stura.

fancu .double sepi x jalge f64 gasnu
    xruti x pilji 2.
fanmo fancu.

girzu .my .cool.

stura .mango
    ckaji .sweetness klesi du f64.
fanmo stura.

# Relative to current package .my .cool
cnino .shit .apple relApple.
relApple.weight = 150.
relApple.weight.

# Reset to global package
girzu .

# Fully qualified reference works from global
cnino .my .cool .shit .apple fqApple.
fqApple.weight = 200.
fqApple.weight.

# Import with pilno (always fully qualified)
pilno .my .cool .shit.

cnino .apple importedApple.
importedApple.weight = 175.
importedApple.weight.

minde .double be importedApple.weight fanmo minde.
```

## Makefile

```makefile
JBOCC ?= ../../build/jbocc

all:
	$(JBOCC) package.jbo -o package

run:
	$(JBOCC) --run package.jbo

asm:
	$(JBOCC) -S package.jbo -o package.S

run-wasm:
	$(JBOCC) --wasm package.wasm package.jbo
	node ../run.mjs package.wasm

clean:
	rm -f package package.S package.o package.wasm
```
