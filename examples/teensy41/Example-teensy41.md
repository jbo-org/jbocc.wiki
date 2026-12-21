> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# Teensy 4.1 (`teensy41`)

i.MX RT1062 @ 600 MHz pin 13 onboard LED blink.

```sh
jbocc --emit examples/teensy41/teensy41.jbo
jbocc --target teensy41 -S examples/teensy41/teensy41.jbo -o teensy41.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`teensy41.jbo`)

```jbo
# Teensy 4.1 — i.MX RT1062 @ 600 MHz pin 13 onboard LED blink
led = 13.
minde .gpio .output be led fanmo minde.
rapli.
minde .gpio .high be led fanmo minde.
minde .delay be 250 fanmo minde.
minde .gpio .low be led fanmo minde.
minde .delay be 250 fanmo minde.
fanmo rapli.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
TARGET ?= teensy41

.PHONY: all asm emit clean

all: teensy41.S

asm: teensy41.S

teensy41.S: teensy41.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: teensy41.jbo
	$(JBOCC) --emit $<

clean:
	rm -f teensy41.S teensy41.o teensy41.elf teensy41.bin
```
