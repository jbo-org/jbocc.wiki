> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# Windows ARM64 (`windows-arm64`)

Win64 ARM64 PE/COFF host check.

```sh
jbocc --emit examples/windows-arm64/windows-arm64.jbo
jbocc --target windows-arm64 -S examples/windows-arm64/windows-arm64.jbo -o windows-arm64.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`windows-arm64.jbo`)

```jbo
# Windows ARM64 — Win64 ARM64 PE/COFF host check
mi cusku lu windows arm sixty four pe li'u.
64 pilji 64.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
TARGET ?= windows-arm64

.PHONY: all asm emit clean

all: windows-arm64.S

asm: windows-arm64.S

windows-arm64.S: windows-arm64.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: windows-arm64.jbo
	$(JBOCC) --emit $<

clean:
	rm -f windows-arm64.S windows-arm64.o windows-arm64.elf windows-arm64.bin
```
