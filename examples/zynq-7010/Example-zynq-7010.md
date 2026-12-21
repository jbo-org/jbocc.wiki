> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# 7010 AD9363 SDR Board (`zynq-7010`)

XC7Z010 + AD9363ABCZ RF init @ 2400 MHz + SPI reg write.

```sh
jbocc --emit examples/zynq-7010/zynq-7010.jbo
jbocc --target zynq-7010 -S examples/zynq-7010/zynq-7010.jbo -o zynq-7010.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`zynq-7010.jbo`)

```jbo
# 7010 AD9363 SDR Board — XC7Z010 + AD9363ABCZ RF init @ 2400 MHz + SPI reg write
minde .rf .init be 2400 fanmo minde.
minde .rf .reg be 16, 1 fanmo minde.
minde .rf .reg be 20, 8 fanmo minde.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
TARGET ?= zynq-7010

.PHONY: all asm emit clean

all: zynq-7010.S

asm: zynq-7010.S

zynq-7010.S: zynq-7010.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: zynq-7010.jbo
	$(JBOCC) --emit $<

clean:
	rm -f zynq-7010.S zynq-7010.o zynq-7010.elf zynq-7010.bin
```
