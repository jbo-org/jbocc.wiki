> [Examples Index](Examples) · [Basic Syntax and Natural Fragment](Basic-Syntax-and-Natural-Fragment)

# Basic Assertions and Queries

[example.jbo](#source-examplejbo) demonstrates the core bridi syntax: asserting binary facts, asking yes/no questions with `xu`, querying missing arguments with `ma`, and writing `#` comments.

## Run

From the repository root:

```sh
jbocc --run examples/example/example.jbo
```

Or compile to a native executable:

```sh
jbocc examples/example/example.jbo -o example-demo
./example-demo
```

Inspect the emitted instructions:

```sh
jbocc --emit examples/example/example.jbo
```

Or use the local [Makefile](#makefile) from `examples/example` (`make`, `make run`, `make asm`, `make run-wasm`, `make clean`).

## Expected output

```text
yes
ma = mi
unknown
ma = ti
```

Queries only see earlier assertions in the same run. Unmatched queries print `unknown`, and lookup results follow the fixed argument order (`mi`, `do`, `ti`, `ta`, `tu`). See [Basic syntax](Language-Specification).

## Source (`example.jbo`)

```text
mi prami do    # I love you
xu mi prami do # Do I love you?
ma prami do    # Who loves you?
xu do prami mi # Do you love me?
do prami ti
do prami ma    # Whom do you love?
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
NODE ?= node

.PHONY: all run asm wasm run-wasm clean

all: example

example: example.jbo
	$(JBOCC) $< -o $@

run: example.jbo
	$(JBOCC) --run $<

asm: example.S

example.S: example.jbo
	$(JBOCC) -S $< -o $@

wasm: example.wasm

example.wasm: example.jbo
	$(JBOCC) --wasm $@ $<

run-wasm: example.wasm
	$(NODE) ../run.mjs $<

clean:
	rm -f example example.S example.o example.wasm
```
