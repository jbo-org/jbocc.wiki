> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# ESP32 16MB + 1.9" ST7789 (`esp32-st7789-19`)

ESP32 1.9-inch ST7789 170x320 backlight pulse on GPIO 32.

```sh
jbocc --emit examples/esp32-st7789-19/esp32-st7789-19.jbo
jbocc --target esp32-st7789-19 -S examples/esp32-st7789-19/esp32-st7789-19.jbo -o esp32-st7789-19.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`esp32-st7789-19.jbo`)

```jbo
# ESP32 16MB + 1.9" ST7789 — ESP32 1.9-inch ST7789 170x320 backlight pulse on GPIO 32
bl = 32.
minde .gpio .output be bl fanmo minde.
rapli.
minde .gpio .high be bl fanmo minde.
minde .delay be 1000 fanmo minde.
minde .gpio .low be bl fanmo minde.
minde .delay be 200 fanmo minde.
fanmo rapli.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
TARGET ?= esp32-st7789-19

.PHONY: all asm emit clean

all: esp32-st7789-19.S

asm: esp32-st7789-19.S

esp32-st7789-19.S: esp32-st7789-19.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: esp32-st7789-19.jbo
	$(JBOCC) --emit $<

clean:
	rm -f esp32-st7789-19.S esp32-st7789-19.o esp32-st7789-19.elf esp32-st7789-19.bin
```
