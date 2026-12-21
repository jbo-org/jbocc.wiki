> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# FreeBSD ARM64 (`freebsd-arm64`)

FreeBSD ELF AArch64 hosted puts check.

```sh
jbocc --emit examples/freebsd-arm64/freebsd-arm64.jbo
jbocc --target freebsd-arm64 -S examples/freebsd-arm64/freebsd-arm64.jbo -o freebsd-arm64.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`freebsd-arm64.jbo`)

```text
# FreeBSD ARM64 — FreeBSD ELF AArch64 hosted puts check
mi cusku lu freebsd arm sixty four elf li'u.
64.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
TARGET ?= freebsd-arm64

.PHONY: all asm emit clean

all: freebsd-arm64.S

asm: freebsd-arm64.S

freebsd-arm64.S: freebsd-arm64.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: freebsd-arm64.jbo
	$(JBOCC) --emit $<

clean:
	rm -f freebsd-arm64.S freebsd-arm64.o freebsd-arm64.elf freebsd-arm64.bin
```
