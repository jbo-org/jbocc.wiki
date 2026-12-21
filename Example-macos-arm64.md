> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# macOS Apple Silicon ARM64 (`macos-arm64`)

Mach-O Apple Silicon ARM64 host check with page math.

```sh
jbocc --emit examples/macos-arm64/macos-arm64.jbo
jbocc --target macos-arm64 -S examples/macos-arm64/macos-arm64.jbo -o macos-arm64.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`macos-arm64.jbo`)

```text
# macOS Apple Silicon ARM64 — Mach-O Apple Silicon ARM64 host check with page math
mi cusku lu macos apple silicon arm li'u.
16384.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
TARGET ?= macos-arm64

.PHONY: all asm emit clean

all: macos-arm64.S

asm: macos-arm64.S

macos-arm64.S: macos-arm64.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: macos-arm64.jbo
	$(JBOCC) --emit $<

clean:
	rm -f macos-arm64.S macos-arm64.o macos-arm64.elf macos-arm64.bin
```
