> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# Type-C D1 Mini ESP32 (`esp32-d1-mini`)

D1 Mini ESP32 GPIO 2 fast pulse.

```sh
jbocc --emit examples/esp32-d1-mini/esp32-d1-mini.jbo
jbocc --target esp32-d1-mini -S examples/esp32-d1-mini/esp32-d1-mini.jbo -o esp32-d1-mini.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`esp32-d1-mini.jbo`)

```jbo
# Type-C D1 Mini ESP32 — D1 Mini ESP32 GPIO 2 fast pulse
led = 2.
minde .gpio .output be led fanmo minde.
rapli.
minde .gpio .high be led fanmo minde.
minde .delay be 100 fanmo minde.
minde .gpio .low be led fanmo minde.
minde .delay be 400 fanmo minde.
fanmo rapli.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
TARGET ?= esp32-d1-mini

.PHONY: all asm emit clean

all: esp32-d1-mini.S

asm: esp32-d1-mini.S

esp32-d1-mini.S: esp32-d1-mini.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: esp32-d1-mini.jbo
	$(JBOCC) --emit $<

clean:
	rm -f esp32-d1-mini.S esp32-d1-mini.o esp32-d1-mini.elf esp32-d1-mini.bin
```
