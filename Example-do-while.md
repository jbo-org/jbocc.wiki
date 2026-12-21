> [Examples Index](Examples) · [Control Flow](Control-Flow)

# Do-While Loops (`gasnu ... cabna <cond> fanmo gasnu`)

Uses Lojban keywords for compile-time `do ... while` loops:
- `gasnu` — start loop (**do**)
- `cabna <condition>` — loop condition (**while** `<condition>`)
- `fanmo gasnu` — close loop (**end do**)

The body always executes **at least once** before `<condition>` is evaluated.

```sh
jbocc --run examples/do-while/do-while.jbo
# 1
# 2
# 3
# 99
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`do-while.jbo`)

```text
# Compile-time do-while loop using Lojban gasnu (do), cabna (while), fanmo gasnu (end do).
i = 1.

gasnu
    i.
    i += 1.
cabna i <= 3.
fanmo gasnu.

# Always executes body at least once even when condition starts false.
gasnu
    99.
cabna false.
fanmo gasnu.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)

.PHONY: all run asm emit clean

all: do-while-demo

do-while-demo: do-while.jbo
	$(JBOCC) $< -o $@

run: do-while.jbo
	$(JBOCC) --run $<

asm: do-while.S

do-while.S: do-while.jbo
	$(JBOCC) -S $< -o $@

emit: do-while.jbo
	$(JBOCC) --emit $<

clean:
	rm -f do-while-demo do-while.S do-while.o
```
