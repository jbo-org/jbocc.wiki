> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# Seeed XIAO MG24 (`xiao-mg24`)

EFR32MG24 Cortex-M33 LED pin 0 blink.

```sh
jbocc --emit examples/xiao-mg24/xiao-mg24.jbo
jbocc --target xiao-mg24 -S examples/xiao-mg24/xiao-mg24.jbo -o xiao-mg24.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`xiao-mg24.jbo`)

```jbo
# Seeed XIAO MG24 — EFR32MG24 Cortex-M33 LED pin 0 blink
led = 0.
minde .gpio .output be led fanmo minde.
rapli.
minde .gpio .high be led fanmo minde.
minde .delay be 500 fanmo minde.
minde .gpio .low be led fanmo minde.
minde .delay be 500 fanmo minde.
fanmo rapli.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
TARGET ?= xiao-mg24

.PHONY: all asm emit clean

all: xiao-mg24.S

asm: xiao-mg24.S

xiao-mg24.S: xiao-mg24.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: xiao-mg24.jbo
	$(JBOCC) --emit $<

clean:
	rm -f xiao-mg24.S xiao-mg24.o xiao-mg24.elf xiao-mg24.bin
```
