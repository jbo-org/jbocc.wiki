> [Examples Index](Examples) · [Lexical Scopes](Lexical-Scopes)

# Lexical Fact Scopes

[scope.jbo](#source-scopejbo) demonstrates nested lexical scopes opened with `tu'e` and closed with `tu'u`. Each block inherits facts from enclosing scopes and drops only facts introduced locally upon exit.

## Run

From the repository root:

```sh
jbocc --run examples/scope/scope.jbo
```

Native compiler driver stopping points:

```sh
jbocc -S examples/scope/scope.jbo        # scope.S
jbocc -c examples/scope/scope.jbo        # scope.o
jbocc scope.o -o scope                   # link the saved object
./scope
jbocc examples/scope/scope.jbo -o demo   # compile and link in one command
jbocc -S -o - examples/scope/scope.jbo   # inspect assembly on stdout
```

Cross-compilation examples:

```sh
jbocc -S --target macos-arm64 examples/scope/scope.jbo -o apple.S
jbocc -c --target windows-x64 examples/scope/scope.jbo -o win.o
jbocc --target linux-riscv examples/scope/scope.jbo -o scope-rv
qemu-riscv64 ./scope-rv
```

WebAssembly:

```sh
jbocc --wasm scope.wasm examples/scope/scope.jbo
node examples/run.mjs scope.wasm
```

Or use the local [Makefile](#makefile) from `examples/scope` (`make`, `make run`, `make asm`, `make run-wasm`, `make clean`).

## Expected output

The program prints visible objects from the innermost scope outwards:

```text
ma = ti, ta, tu
ma = ti, ta
ma = ti
```

Up to 64 scopes can nest. See [Lexical fact scopes](Language-Specification).

## Source (`scope.jbo`)

```text
mi citka ti
tu'e
    mi citka ta
    tu'e
        mi citka tu
        mi citka ma
    tu'u
    mi citka ma
tu'u
mi citka ma
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
NODE ?= node

.PHONY: all run asm wasm run-wasm clean

all: scope

scope: scope.jbo
	$(JBOCC) $< -o $@

run: scope.jbo
	$(JBOCC) --run $<

asm: scope.S

scope.S: scope.jbo
	$(JBOCC) -S $< -o $@

wasm: scope.wasm

scope.wasm: scope.jbo
	$(JBOCC) --wasm $@ $<

run-wasm: scope.wasm
	$(NODE) ../run.mjs $<

clean:
	rm -f scope scope.S scope.o scope.wasm
```
