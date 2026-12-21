> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# Linux x86-64 (`linux-x64`)

Bare-metal static Linux x86-64 syscall check.

```sh
jbocc --emit examples/linux-x64/linux-x64.jbo
jbocc --target linux-x64 -S examples/linux-x64/linux-x64.jbo -o linux-x64.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`linux-x64.jbo`)

```jbo
# Linux x86-64 — Bare-metal static Linux x86-64 syscall check
mi cusku lu linux sixty four static syscall li'u.
1 sumji 60.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
TARGET ?= linux-x64

.PHONY: all asm emit clean

all: linux-x64.S

asm: linux-x64.S

linux-x64.S: linux-x64.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: linux-x64.jbo
	$(JBOCC) --emit $<

clean:
	rm -f linux-x64.S linux-x64.o linux-x64.elf linux-x64.bin
```
