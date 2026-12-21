> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# RP2350 Matrix (`rp2350-matrix`)

RP2350 8x8 RGB Matrix Dout pin (GPIO 25) pulse.

```sh
jbocc --emit examples/rp2350-matrix/rp2350-matrix.jbo
jbocc --target rp2350-matrix -S examples/rp2350-matrix/rp2350-matrix.jbo -o rp2350-matrix.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`rp2350-matrix.jbo`)

```jbo
# RP2350 Matrix — RP2350 8x8 RGB Matrix Dout pin (GPIO 25) pulse
dout = 25.
minde .gpio .output be dout fanmo minde.
rapli.
minde .gpio .high be dout fanmo minde.
minde .delay be 100 fanmo minde.
minde .gpio .low be dout fanmo minde.
minde .delay be 400 fanmo minde.
fanmo rapli.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
TARGET ?= rp2350-matrix

.PHONY: all asm emit clean

all: rp2350-matrix.S

asm: rp2350-matrix.S

rp2350-matrix.S: rp2350-matrix.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: rp2350-matrix.jbo
	$(JBOCC) --emit $<

clean:
	rm -f rp2350-matrix.S rp2350-matrix.o rp2350-matrix.elf rp2350-matrix.bin
```
