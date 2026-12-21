> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# OpenBSD x86-64 (`openbsd-x64`)

OpenBSD ELF x86-64 hosted puts check.

```sh
jbocc --emit examples/openbsd-x64/openbsd-x64.jbo
jbocc --target openbsd-x64 -S examples/openbsd-x64/openbsd-x64.jbo -o openbsd-x64.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`openbsd-x64.jbo`)

```text
# OpenBSD x86-64 — OpenBSD ELF x86-64 hosted puts check
mi cusku lu openbsd sixty four elf puts li'u.
64.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
TARGET ?= openbsd-x64

.PHONY: all asm emit clean

all: openbsd-x64.S

asm: openbsd-x64.S

openbsd-x64.S: openbsd-x64.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: openbsd-x64.jbo
	$(JBOCC) --emit $<

clean:
	rm -f openbsd-x64.S openbsd-x64.o openbsd-x64.elf openbsd-x64.bin
```
