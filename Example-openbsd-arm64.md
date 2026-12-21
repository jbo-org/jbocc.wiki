> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# OpenBSD ARM64 (`openbsd-arm64`)

OpenBSD ELF AArch64 hosted puts check.

```sh
jbocc --emit examples/openbsd-arm64/openbsd-arm64.jbo
jbocc --target openbsd-arm64 -S examples/openbsd-arm64/openbsd-arm64.jbo -o openbsd-arm64.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`openbsd-arm64.jbo`)

```text
# OpenBSD ARM64 — OpenBSD ELF AArch64 hosted puts check
mi cusku lu openbsd arm sixty four elf li'u.
64.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
TARGET ?= openbsd-arm64

.PHONY: all asm emit clean

all: openbsd-arm64.S

asm: openbsd-arm64.S

openbsd-arm64.S: openbsd-arm64.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: openbsd-arm64.jbo
	$(JBOCC) --emit $<

clean:
	rm -f openbsd-arm64.S openbsd-arm64.o openbsd-arm64.elf openbsd-arm64.bin
```
