> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# RP2040 / Raspberry Pi Pico (`rp2040`)

Pico onboard LED (GPIO 25) blink.

```sh
jbocc --emit examples/rp2040/rp2040.jbo
jbocc --target rp2040 -S examples/rp2040/rp2040.jbo -o rp2040.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`rp2040.jbo`)

```jbo
# RP2040 / Raspberry Pi Pico — Pico onboard LED (GPIO 25) blink
led = 25.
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
TARGET ?= rp2040

.PHONY: all asm emit clean

all: rp2040.S

asm: rp2040.S

rp2040.S: rp2040.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: rp2040.jbo
	$(JBOCC) --emit $<

clean:
	rm -f rp2040.S rp2040.o rp2040.elf rp2040.bin
```
