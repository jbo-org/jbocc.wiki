> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# reComputer J4012 Classic (`recomputer-j4012`)

Jetson Orin NX 16GB, 100 TOPS JetPack 5.x check.

```sh
jbocc --emit examples/recomputer-j4012/recomputer-j4012.jbo
jbocc --target recomputer-j4012 -S examples/recomputer-j4012/recomputer-j4012.jbo -o recomputer-j4012.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`recomputer-j4012.jbo`)

```text
# reComputer J4012 Classic — Jetson Orin NX 16GB, 100 TOPS JetPack 5.x check
mi cusku lu recomputer orin nx classic tops li'u.
100.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
TARGET ?= recomputer-j4012

.PHONY: all asm emit clean

all: recomputer-j4012.S

asm: recomputer-j4012.S

recomputer-j4012.S: recomputer-j4012.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: recomputer-j4012.jbo
	$(JBOCC) --emit $<

clean:
	rm -f recomputer-j4012.S recomputer-j4012.o recomputer-j4012.elf recomputer-j4012.bin
```
