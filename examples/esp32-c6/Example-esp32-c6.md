> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# ESP32-C6 (`esp32-c6`)

ESP32-C6 ST7789 240x240 display demo.

```sh
jbocc --emit examples/esp32-c6/esp32-c6.jbo
jbocc --target esp32-c6 -S examples/esp32-c6/esp32-c6.jbo -o esp32-c6.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`esp32-c6.jbo`)

```jbo
# ESP32-C6 — ESP32-C6 ST7789 240x240 display demo
minde .display .spi be 18, 19, 20, 21, 22 fanmo minde.
minde .display .init be 1 fanmo minde.
minde .display .clear be 0 fanmo minde.
minde .display .rect be 40, 40, 160, 160, 63488 fanmo minde.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
TARGET ?= esp32-c6

.PHONY: all asm emit clean

all: esp32-c6.S

asm: esp32-c6.S

esp32-c6.S: esp32-c6.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: esp32-c6.jbo
	$(JBOCC) --emit $<

clean:
	rm -f esp32-c6.S esp32-c6.o esp32-c6.elf esp32-c6.bin
```
