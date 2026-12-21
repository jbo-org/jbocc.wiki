> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# NetBSD x86-64 (`netbsd-x64`)

NetBSD ELF x86-64 hosted puts check.

```sh
jbocc --emit examples/netbsd-x64/netbsd-x64.jbo
jbocc --target netbsd-x64 -S examples/netbsd-x64/netbsd-x64.jbo -o netbsd-x64.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`netbsd-x64.jbo`)

```text
# NetBSD x86-64 — NetBSD ELF x86-64 hosted puts check
mi cusku lu netbsd sixty four elf puts li'u.
64.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
TARGET ?= netbsd-x64

.PHONY: all asm emit clean

all: netbsd-x64.S

asm: netbsd-x64.S

netbsd-x64.S: netbsd-x64.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: netbsd-x64.jbo
	$(JBOCC) --emit $<

clean:
	rm -f netbsd-x64.S netbsd-x64.o netbsd-x64.elf netbsd-x64.bin
```
