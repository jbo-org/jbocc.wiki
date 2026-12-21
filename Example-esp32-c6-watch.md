> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# ESP32-C6 2.06" AMOLED Watch (`esp32-c6-watch`)

C6 410x502 AMOLED watch ST7789/display test rect.

```sh
jbocc --emit examples/esp32-c6-watch/esp32-c6-watch.jbo
jbocc --target esp32-c6-watch -S examples/esp32-c6-watch/esp32-c6-watch.jbo -o esp32-c6-watch.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`esp32-c6-watch.jbo`)

```text
# ESP32-C6 2.06" AMOLED Watch — C6 410x502 AMOLED watch ST7789/display test rect
.display .spi(18, 19, 20, 21, 22).
.display .init(1).
.display .clear(0).
.display .pixel(20, 20, 65535).
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
TARGET ?= esp32-c6-watch

.PHONY: all asm emit clean

all: esp32-c6-watch.S

asm: esp32-c6-watch.S

esp32-c6-watch.S: esp32-c6-watch.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: esp32-c6-watch.jbo
	$(JBOCC) --emit $<

clean:
	rm -f esp32-c6-watch.S esp32-c6-watch.o esp32-c6-watch.elf esp32-c6-watch.bin
```
