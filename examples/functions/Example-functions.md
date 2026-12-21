> [Examples Index](Examples) · [Functions and Operator Overloading](Functions-and-Operator-Overloading)

# Functions

[functions.jbo](#source-functionsjbo) demonstrates period-delimited function definitions with `fancu ... gasnu ... fanmo fancu`:

- Single-segment (`.square`) and multi-word dotted names (`.area .of .rectangle`, `.sum .of .squares`)
- Local assignments inside a function body, returning the final expression
- Nested function calls folded at compile time

## Run

From the repository root:

Functions declare a required return type (`namcu`, `jetnu`, `lerfu`, or `noda`) before `gasnu` and return values explicitly with `xruti <expr>`.

```sh
jbocc --run examples/functions/functions.jbo
```

Or compile to a native executable:

Functions declare a required return type (`namcu`, `jetnu`, `lerfu`, or `noda`) before `gasnu` and return values explicitly with `xruti <expr>`.

```sh
jbocc examples/functions/functions.jbo -o functions-demo
./functions-demo
```

Or use the local [Makefile](#makefile) from `examples/functions` (`make`, `make run`, `make asm`, `make run-wasm`, `make clean`).

## Expected output

```text
42
25
36
```

Each segment of a function name starts with a dot and is case insensitive. Definitions must appear before use and are folded at compile time. See [Math and functions](Language-Specification).

## Source (`functions.jbo`)

```jbo
fancu .square sepi .x du namcu jalge namcu gasnu
    xruti .x tenfa 2.
fanmo fancu

fancu .area .of .rectangle sepi .width du namcu e .height du namcu jalge namcu gasnu
    xruti .width pilji .height.
fanmo fancu

fancu .sum .of .squares sepi .a du namcu e .b du namcu jalge namcu gasnu
    .first du .square(.a).
    .second du .square(.b).
    xruti .first sumji .second.
fanmo fancu

.area .of .rectangle(6, 7).
.sum .of .squares(3, 4).
.square(.area .of .rectangle(2, 3)).
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
NODE ?= node

.PHONY: all run asm wasm run-wasm clean

all: functions

functions: functions.jbo
	$(JBOCC) $< -o $@

run: functions.jbo
	$(JBOCC) --run $<

asm: functions.S

functions.S: functions.jbo
	$(JBOCC) -S $< -o $@

wasm: functions.wasm

functions.wasm: functions.jbo
	$(JBOCC) --wasm $@ $<

run-wasm: functions.wasm
	$(NODE) ../run.mjs $<

clean:
	rm -f functions functions.S functions.o functions.wasm
```
