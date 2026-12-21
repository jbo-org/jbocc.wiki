> [Examples Index](Examples) · [Control Flow](Control-Flow)

# Conditionals (`ganai ... gi ... fanmo ganai`)

Uses Lojban keywords for compile-time conditional blocks:
- `ganai <condition> gi` — start conditional (`if ... then`)
- `fanmo ganai` — close conditional (`end if`)

```sh
jbocc --run examples/if/if.jbo
# x is greater than five
# 20
```

Supports nesting up to 64 levels, all math/Boolean expressions as conditions, and works across every target backend (`--run`, `--emit`, native assembly, WebAssembly, and embedded MCUs). See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`if.jbo`)

```jbo
# Compile-time conditionals using Lojban ganai (if), gi (then), fanmo ganai (end if).
x = 10.

ganai x > 5 gi
    mi cusku lu x is greater than five li'u.
    ganai x == 10 gi
        x pilji 2.
    fanmo ganai.
fanmo ganai.

ganai x < 0 gi
    mi cusku lu this branch is skipped li'u.
    999.
fanmo ganai.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)

.PHONY: all run asm emit clean

all: if-demo

if-demo: if.jbo
	$(JBOCC) $< -o $@

run: if.jbo
	$(JBOCC) --run $<

asm: if.S

if.S: if.jbo
	$(JBOCC) -S $< -o $@

emit: if.jbo
	$(JBOCC) --emit $<

clean:
	rm -f if-demo if.S if.o
```
