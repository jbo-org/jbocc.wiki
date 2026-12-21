> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# FreeBSD x86-64 (`freebsd-x64`)

FreeBSD ELF x86-64 hosted puts check.

```sh
jbocc --emit examples/freebsd-x64/freebsd-x64.jbo
jbocc --target freebsd-x64 -S examples/freebsd-x64/freebsd-x64.jbo -o freebsd-x64.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`freebsd-x64.jbo`)

```text
# FreeBSD x86-64 — FreeBSD ELF x86-64 hosted puts check
mi cusku lu freebsd sixty four elf puts li'u.
64.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
TARGET ?= freebsd-x64

.PHONY: all asm emit clean

all: freebsd-x64.S

asm: freebsd-x64.S

freebsd-x64.S: freebsd-x64.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: freebsd-x64.jbo
	$(JBOCC) --emit $<

clean:
	rm -f freebsd-x64.S freebsd-x64.o freebsd-x64.elf freebsd-x64.bin
```
