> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# XTEINK X3 eBook Reader (`xteink-x3`)

XTEINK X3 ESP32-C3 SPI e-paper clear demo.

```sh
jbocc --emit examples/xteink-x3/xteink-x3.jbo
jbocc --target xteink-x3 -S examples/xteink-x3/xteink-x3.jbo -o xteink-x3.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`xteink-x3.jbo`)

```jbo
# XTEINK X3 eBook Reader — XTEINK X3 ESP32-C3 SPI e-paper clear demo
minde .display .spi be 4, 5, 6, 7, 10 fanmo minde.
minde .display .init be 3 fanmo minde.
minde .display .clear be 0 fanmo minde.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
TARGET ?= xteink-x3

.PHONY: all asm emit clean

all: xteink-x3.S

asm: xteink-x3.S

xteink-x3.S: xteink-x3.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: xteink-x3.jbo
	$(JBOCC) --emit $<

clean:
	rm -f xteink-x3.S xteink-x3.o xteink-x3.elf xteink-x3.bin
```
