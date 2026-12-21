> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# Teensy 2.0++ (`teensy2pp`)

AT90USB1286 onboard D6 LED blink.

```sh
jbocc --emit examples/teensy2pp/teensy2pp.jbo
jbocc --target teensy2pp -S examples/teensy2pp/teensy2pp.jbo -o teensy2pp.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`teensy2pp.jbo`)

```jbo
# Teensy 2.0++ — AT90USB1286 onboard D6 LED blink
led = 6.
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
TARGET ?= teensy2pp

.PHONY: all asm emit clean

all: teensy2pp.S

asm: teensy2pp.S

teensy2pp.S: teensy2pp.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: teensy2pp.jbo
	$(JBOCC) --emit $<

clean:
	rm -f teensy2pp.S teensy2pp.o teensy2pp.elf teensy2pp.bin
```
