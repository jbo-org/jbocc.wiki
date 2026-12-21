> [Examples Index](Examples) · [Boolean Logic and Testing](Boolean-Logic-and-Testing)

# Prefix Boolean Logic

[logic.jbo](#source-logicjbo) demonstrates Boolean `test` expressions combining fact membership with prefix operators: `na` (NOT), `je` (AND), and `ja` (inclusive OR).

> Note: `logic.jbo` uses jbocc's **custom prefix language**, not standard Lojban grammar.

## Run

From the repository root:

```sh
jbocc --run examples/logic/logic.jbo
```

Or compile to a native executable:

```sh
jbocc examples/logic/logic.jbo -o logic-demo
./logic-demo
```

Or use the local [Makefile](#makefile) from `examples/logic` (`make`, `make run`, `make asm`, `make run-wasm`, `make clean`).

## Expected output

```text
true
true
false
```

In `test` expressions, an absent fact evaluates to `false` (unlike `xu` queries, which report `unknown`). Expressions are folded at compile time during assembly and WebAssembly generation; `--emit` does not accept `test` statements. See [Boolean expressions](Language-Specification).

## Source (`logic.jbo`)

```text
mi prami do
test je (mi prami do) (na (do prami mi))
test ja false (mi prami do)
test na true
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
NODE ?= node

.PHONY: all run asm wasm run-wasm clean

all: logic

logic: logic.jbo
	$(JBOCC) $< -o $@

run: logic.jbo
	$(JBOCC) --run $<

asm: logic.S

logic.S: logic.jbo
	$(JBOCC) -S $< -o $@

wasm: logic.wasm

logic.wasm: logic.jbo
	$(JBOCC) --wasm $@ $<

run-wasm: logic.wasm
	$(NODE) ../run.mjs $<

clean:
	rm -f logic logic.S logic.o logic.wasm
```
