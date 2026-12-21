> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# Waveshare RP2350B-Plus-W (`rp2350b-plus-w`)

RP2350B-Plus-W Wi-Fi/BT GPIO 25 blink.

```sh
jbocc --emit examples/rp2350b-plus-w/rp2350b-plus-w.jbo
jbocc --target rp2350b-plus-w -S examples/rp2350b-plus-w/rp2350b-plus-w.jbo -o rp2350b-plus-w.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`rp2350b-plus-w.jbo`)

```jbo
# Waveshare RP2350B-Plus-W — RP2350B-Plus-W Wi-Fi/BT GPIO 25 blink
led = 25.
minde .gpio .output be led fanmo minde.
rapli.
minde .gpio .high be led fanmo minde.
minde .delay be 250 fanmo minde.
minde .gpio .low be led fanmo minde.
minde .delay be 750 fanmo minde.
fanmo rapli.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
TARGET ?= rp2350b-plus-w

.PHONY: all asm emit clean

all: rp2350b-plus-w.S

asm: rp2350b-plus-w.S

rp2350b-plus-w.S: rp2350b-plus-w.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: rp2350b-plus-w.jbo
	$(JBOCC) --emit $<

clean:
	rm -f rp2350b-plus-w.S rp2350b-plus-w.o rp2350b-plus-w.elf rp2350b-plus-w.bin
```
