> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# reComputer J4012 Super (`recomputer-j4012-super`)

Jetson Orin NX 16GB, 157 TOPS MAXN 40W check.

```sh
jbocc --emit examples/recomputer-j4012-super/recomputer-j4012-super.jbo
jbocc --target recomputer-j4012-super -S examples/recomputer-j4012-super/recomputer-j4012-super.jbo -o recomputer-j4012-super.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`recomputer-j4012-super.jbo`)

```text
# reComputer J4012 Super — Jetson Orin NX 16GB, 157 TOPS MAXN 40W check
mi cusku lu recomputer orin nx super maxn li'u.
157.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
TARGET ?= recomputer-j4012-super

.PHONY: all asm emit clean

all: recomputer-j4012-super.S

asm: recomputer-j4012-super.S

recomputer-j4012-super.S: recomputer-j4012-super.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: recomputer-j4012-super.jbo
	$(JBOCC) --emit $<

clean:
	rm -f recomputer-j4012-super.S recomputer-j4012-super.o recomputer-j4012-super.elf recomputer-j4012-super.bin
```
