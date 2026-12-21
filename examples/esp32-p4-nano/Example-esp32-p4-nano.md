> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# ESP32-P4-NANO (`esp32-p4-nano`)

ESP32-P4-NANO 32MB PSRAM GPIO 26 status pulse.

```sh
jbocc --emit examples/esp32-p4-nano/esp32-p4-nano.jbo
jbocc --target esp32-p4-nano -S examples/esp32-p4-nano/esp32-p4-nano.jbo -o esp32-p4-nano.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`esp32-p4-nano.jbo`)

```jbo
# ESP32-P4-NANO — ESP32-P4-NANO 32MB PSRAM GPIO 26 status pulse
led = 26.
minde .gpio .output be led fanmo minde.
rapli.
minde .gpio .high be led fanmo minde.
minde .delay be 200 fanmo minde.
minde .gpio .low be led fanmo minde.
minde .delay be 800 fanmo minde.
fanmo rapli.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
TARGET ?= esp32-p4-nano

.PHONY: all asm emit clean

all: esp32-p4-nano.S

asm: esp32-p4-nano.S

esp32-p4-nano.S: esp32-p4-nano.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: esp32-p4-nano.jbo
	$(JBOCC) --emit $<

clean:
	rm -f esp32-p4-nano.S esp32-p4-nano.o esp32-p4-nano.elf esp32-p4-nano.bin
```
