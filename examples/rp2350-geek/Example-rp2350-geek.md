> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# Waveshare RP2350 GEEK (`rp2350-geek`)

RP2350 GEEK 1.14" LCD backlight GPIO 25 pulse.

```sh
jbocc --emit examples/rp2350-geek/rp2350-geek.jbo
jbocc --target rp2350-geek -S examples/rp2350-geek/rp2350-geek.jbo -o rp2350-geek.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`rp2350-geek.jbo`)

```jbo
# Waveshare RP2350 GEEK — RP2350 GEEK 1.14" LCD backlight GPIO 25 pulse
bl = 25.
minde .gpio .output be bl fanmo minde.
rapli.
minde .gpio .high be bl fanmo minde.
minde .delay be 600 fanmo minde.
minde .gpio .low be bl fanmo minde.
minde .delay be 200 fanmo minde.
fanmo rapli.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
TARGET ?= rp2350-geek

.PHONY: all asm emit clean

all: rp2350-geek.S

asm: rp2350-geek.S

rp2350-geek.S: rp2350-geek.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: rp2350-geek.jbo
	$(JBOCC) --emit $<

clean:
	rm -f rp2350-geek.S rp2350-geek.o rp2350-geek.elf rp2350-geek.bin
```
