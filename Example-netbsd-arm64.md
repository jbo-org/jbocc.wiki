> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# NetBSD ARM64 (`netbsd-arm64`)

NetBSD ELF AArch64 hosted puts check.

```sh
jbocc --emit examples/netbsd-arm64/netbsd-arm64.jbo
jbocc --target netbsd-arm64 -S examples/netbsd-arm64/netbsd-arm64.jbo -o netbsd-arm64.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`netbsd-arm64.jbo`)

```text
# NetBSD ARM64 — NetBSD ELF AArch64 hosted puts check
mi cusku lu netbsd arm sixty four elf li'u.
64.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
TARGET ?= netbsd-arm64

.PHONY: all asm emit clean

all: netbsd-arm64.S

asm: netbsd-arm64.S

netbsd-arm64.S: netbsd-arm64.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: netbsd-arm64.jbo
	$(JBOCC) --emit $<

clean:
	rm -f netbsd-arm64.S netbsd-arm64.o netbsd-arm64.elf netbsd-arm64.bin
```
