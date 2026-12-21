> [Examples Index](Examples) · [Basic Syntax and Natural Fragment](Basic-Syntax-and-Natural-Fragment)

# Natural Fragment

[natural.jbo](#source-naturaljbo) demonstrates the extended natural bridi syntax:

- `.i` sentence separators
- `se` argument place conversion (`do se prami mi` matches `mi prami do`)
- Two-word tanru predicates (`nelci pendo`) as distinct opaque binary relations
- Linked second arguments with `be ... be'o`
- Explicit `na` negation stored independently of positive facts

## Run

From the repository root:

```sh
jbocc --run examples/natural/natural.jbo
```

Or compile to a native executable:

```sh
jbocc examples/natural/natural.jbo -o natural-demo
./natural-demo
```

Or use the local [Makefile](#makefile) from `examples/natural` (`make`, `make run`, `make asm`, `make run-wasm`, `make clean`).

## Expected output

```text
yes
yes
unknown
yes
yes
unknown
```

Asserting `mi nelci pendo do` does not assert `mi pendo do`, and asserting `do na prami mi` does not imply a positive fact. See [Natural fragment](Language-Specification).

## Source (`natural.jbo`)

```text
mi prami do .i xu do se prami mi
mi nelci pendo do .i xu mi nelci pendo do .i xu mi pendo do
mi citka be ti be'o .i xu mi citka ti
do na prami mi .i xu do na prami mi .i xu do prami mi
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
NODE ?= node

.PHONY: all run asm wasm run-wasm clean

all: natural

natural: natural.jbo
	$(JBOCC) $< -o $@

run: natural.jbo
	$(JBOCC) --run $<

asm: natural.S

natural.S: natural.jbo
	$(JBOCC) -S $< -o $@

wasm: natural.wasm

natural.wasm: natural.jbo
	$(JBOCC) --wasm $@ $<

run-wasm: natural.wasm
	$(NODE) ../run.mjs $<

clean:
	rm -f natural natural.S natural.o natural.wasm
```
