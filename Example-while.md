> [Examples Index](Examples) · [Control Flow](Control-Flow)

# While Loops (`cabna ... gasnu ... fanmo cabna`)

Uses Lojban keywords for compile-time while loops:
- `cabna <condition> gasnu` — start loop (`while <condition> do`)
- `fanmo cabna` — close loop (`end while`)

```sh
jbocc --run examples/while/while.jbo
# 1
# 2
# 3
# 4
# 5
# 15
```

Supports nesting (up to 16 levels), `ganai ... gi ... fanmo ganai` inside loop bodies, all math/Boolean/Lojban conditions (`> 0` is true, `<= 0` is false), and works across every target backend. See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`while.jbo`)

```text
# Compile-time while loop using Lojban cabna (while), gasnu (do), fanmo cabna (end while).
i = 1.
sum = 0.

cabna i <= 5 gasnu
    sum += i.
    i.
    i += 1.
fanmo cabna.

sum.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)

.PHONY: all run asm emit clean

all: while-demo

while-demo: while.jbo
	$(JBOCC) $< -o $@

run: while.jbo
	$(JBOCC) --run $<

asm: while.S

while.S: while.jbo
	$(JBOCC) -S $< -o $@

emit: while.jbo
	$(JBOCC) --emit $<

clean:
	rm -f while-demo while.S while.o
```
