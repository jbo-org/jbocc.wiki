> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# Windows x64 (`windows-x64`)

Win64 PE/COFF shadow-space ABI check.

```sh
jbocc --emit examples/windows-x64/windows-x64.jbo
jbocc --target windows-x64 -S examples/windows-x64/windows-x64.jbo -o windows-x64.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`windows-x64.jbo`)

```jbo
# Windows x64 — Win64 PE/COFF shadow-space ABI check
mi cusku lu windows sixty four pe abi li'u.
32 sumji 8.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
TARGET ?= windows-x64

.PHONY: all asm emit clean

all: windows-x64.S

asm: windows-x64.S

windows-x64.S: windows-x64.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: windows-x64.jbo
	$(JBOCC) --emit $<

clean:
	rm -f windows-x64.S windows-x64.o windows-x64.elf windows-x64.bin
```
