> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# Linux SPARC64 (`linux-sparc64`)

SPARC V9 64-bit hosted puts check.

```sh
jbocc --emit examples/linux-sparc64/linux-sparc64.jbo
jbocc --target linux-sparc64 -S examples/linux-sparc64/linux-sparc64.jbo -o linux-sparc64.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`linux-sparc64.jbo`)

```text
# Linux SPARC64 — SPARC V9 64-bit hosted puts check
mi cusku lu linux sparc sixty four elf li'u.
9.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
TARGET ?= linux-sparc64

.PHONY: all asm emit clean

all: linux-sparc64.S

asm: linux-sparc64.S

linux-sparc64.S: linux-sparc64.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: linux-sparc64.jbo
	$(JBOCC) --emit $<

clean:
	rm -f linux-sparc64.S linux-sparc64.o linux-sparc64.elf linux-sparc64.bin
```
