> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# ESP32-C5 (`esp32-c5`)

ESP32-C5 dual-band 2.4/5 GHz Wi-Fi 6 GPIO 6 blink.

```sh
jbocc --emit examples/esp32-c5/esp32-c5.jbo
jbocc --target esp32-c5 -S examples/esp32-c5/esp32-c5.jbo -o esp32-c5.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`esp32-c5.jbo`)

```jbo
# ESP32-C5 — ESP32-C5 dual-band 2.4/5 GHz Wi-Fi 6 GPIO 6 blink
led = 6.
minde .gpio .output be led fanmo minde.
rapli.
minde .gpio .high be led fanmo minde.
minde .delay be 350 fanmo minde.
minde .gpio .low be led fanmo minde.
minde .delay be 350 fanmo minde.
fanmo rapli.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
TARGET ?= esp32-c5

.PHONY: all asm emit clean

all: esp32-c5.S

asm: esp32-c5.S

esp32-c5.S: esp32-c5.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: esp32-c5.jbo
	$(JBOCC) --emit $<

clean:
	rm -f esp32-c5.S esp32-c5.o esp32-c5.elf esp32-c5.bin
```
