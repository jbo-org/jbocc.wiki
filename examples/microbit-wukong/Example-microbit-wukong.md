> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# micro:bit Wukong (`microbit-wukong`)

Wukong servo S0 sweep + motor M1 drive.

```sh
jbocc --emit examples/microbit-wukong/microbit-wukong.jbo
jbocc --target microbit-wukong -S examples/microbit-wukong/microbit-wukong.jbo -o microbit-wukong.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`microbit-wukong.jbo`)

```jbo
# micro:bit Wukong — Wukong servo S0 sweep + motor M1 drive
minde .servo .set be 0, 90 fanmo minde.
minde .motor .set be 1, 50 fanmo minde.
minde .delay be 500 fanmo minde.
minde .servo .set be 0, 0 fanmo minde.
minde .motor .set be 1, 0 fanmo minde.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
TARGET ?= microbit-wukong

.PHONY: all asm emit clean

all: microbit-wukong.S

asm: microbit-wukong.S

microbit-wukong.S: microbit-wukong.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: microbit-wukong.jbo
	$(JBOCC) --emit $<

clean:
	rm -f microbit-wukong.S microbit-wukong.o microbit-wukong.elf microbit-wukong.bin
```
