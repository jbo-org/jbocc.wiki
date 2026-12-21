> [Examples Index](Examples) · [Math and Expressions](Math-and-Expressions)

# Compile-Time Math and Scoped Variables

[math.jbo](#source-mathjbo) demonstrates jbocc's compile-time expression evaluator:

- Arithmetic and power operators (`**=`, `+`, `*`, `/`, `//`, `%`)
- Bitwise XOR (`^`) and comparisons (`==`, `<`)
- Short-circuit logical evaluation (`&&`, `!`) where skipped right-hand side effects (`++x`) do not run
- Scoped variable updates inside `tu'e` / `tu'u` blocks that leave outer bindings intact

## Run

From the repository root:

```sh
jbocc --run examples/math/math.jbo
```

Or compile to a native executable:

```sh
jbocc examples/math/math.jbo -o math-demo
./math-demo
```

Or use the local [Makefile](#makefile) from `examples/math` (`make`, `make run`, `make asm`, `make run-wasm`, `make clean`).

## Expected output

```text
16
1.6
2
2
11
true
12
13
8
false
8
```

All expressions are evaluated at compile time using C double precision (signed 32-bit integers for bitwise operations), so generated binaries print the folded results without a runtime math interpreter. See [Math and functions](Language-Specification).

## Source (`math.jbo`)

```jbo
# Arithmetic is evaluated before code generation.
x = 2
x **= 3
x sumji 4 pilji 2
x dilcu 5
x // 3
x % 3
x ^ 3
x == 8 && !(x < 0)
tu'e
    x += 4
    x++
    x
tu'u
x
false && (++x > 0)
x
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
NODE ?= node

.PHONY: all run asm wasm run-wasm clean

all: math

math: math.jbo
	$(JBOCC) $< -o $@

run: math.jbo
	$(JBOCC) --run $<

asm: math.S

math.S: math.jbo
	$(JBOCC) -S $< -o $@

wasm: math.wasm

math.wasm: math.jbo
	$(JBOCC) --wasm $@ $<

run-wasm: math.wasm
	$(NODE) ../run.mjs $<

clean:
	rm -f math math.S math.o math.wasm
```
