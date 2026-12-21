> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# macOS Intel x86-64 (`macos-x64`)

Mach-O Intel x86-64 host check with Mach-O symbol math.

```sh
jbocc --emit examples/macos-x64/macos-x64.jbo
jbocc --target macos-x64 -S examples/macos-x64/macos-x64.jbo -o macos-x64.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`macos-x64.jbo`)

```jbo
# macOS Intel x86-64 — Mach-O Intel x86-64 host check with Mach-O symbol math
mi cusku lu macos intel sixty four mach li'u.
64 pilji 16.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
TARGET ?= macos-x64

.PHONY: all asm emit clean

all: macos-x64.S

asm: macos-x64.S

macos-x64.S: macos-x64.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: macos-x64.jbo
	$(JBOCC) --emit $<

clean:
	rm -f macos-x64.S macos-x64.o macos-x64.elf macos-x64.bin
```
