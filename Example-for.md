> [Examples Index](Examples) · [Control Flow](Control-Flow)

# For Loops (`ro ... gasnu ... fanmo ro`)

Uses Lojban keywords for compile-time `for` loops:
- `ro <init>; <condition>; <step> gasnu` — start loop (`for <init>; <condition>; <step> do`)
- `fanmo ro` — close loop (`end for`)

`<init>` can be an assignment (e.g. `i = 1`) or a bare iterator name (defaults to `0` if undefined, or reuses an existing binding).

```sh
jbocc --run examples/for/for.jbo
# 1
# 2
# 3
# 4
# 5
# 15
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`for.jbo`)

```text
# Compile-time for loop using Lojban ro (for), gasnu (do), fanmo ro (end for).
sum = 0.

ro i = 1; i <= 5; i += 1 gasnu
    sum += i.
    i.
fanmo ro.

sum.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)

.PHONY: all run asm emit clean

all: for-demo

for-demo: for.jbo
	$(JBOCC) $< -o $@

run: for.jbo
	$(JBOCC) --run $<

asm: for.S

for.S: for.jbo
	$(JBOCC) -S $< -o $@

emit: for.jbo
	$(JBOCC) --emit $<

clean:
	rm -f for-demo for.S for.o
```
