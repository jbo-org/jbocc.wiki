> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# Linux ARM64 (`linux-arm64`)

AArch64 ELF host ABI check with 64-bit register math.

```sh
jbocc --emit examples/linux-arm64/linux-arm64.jbo
jbocc --target linux-arm64 -S examples/linux-arm64/linux-arm64.jbo -o linux-arm64.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`linux-arm64.jbo`)

```jbo
# Linux ARM64 — AArch64 ELF host ABI check with 64-bit register math
mi cusku lu linux arm sixty four elf li'u.
2 tenfa 39.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
TARGET ?= linux-arm64

.PHONY: all asm emit clean

all: linux-arm64.S

asm: linux-arm64.S

linux-arm64.S: linux-arm64.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: linux-arm64.jbo
	$(JBOCC) --emit $<

clean:
	rm -f linux-arm64.S linux-arm64.o linux-arm64.elf linux-arm64.bin
```
