> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# ESP32-DevKitC-32 (`esp32-devkitc-32`)

DevKitC-32 30-pin terminal shield GPIO 16/17 alternating.

```sh
jbocc --emit examples/esp32-devkitc-32/esp32-devkitc-32.jbo
jbocc --target esp32-devkitc-32 -S examples/esp32-devkitc-32/esp32-devkitc-32.jbo -o esp32-devkitc-32.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`esp32-devkitc-32.jbo`)

```jbo
# ESP32-DevKitC-32 — DevKitC-32 30-pin terminal shield GPIO 16/17 alternating
a = 16.
b = 17.
minde .gpio .output be a fanmo minde.
minde .gpio .output be b fanmo minde.
rapli.
minde .gpio .high be a fanmo minde.
minde .gpio .low be b fanmo minde.
minde .delay be 250 fanmo minde.
minde .gpio .low be a fanmo minde.
minde .gpio .high be b fanmo minde.
minde .delay be 250 fanmo minde.
fanmo rapli.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
TARGET ?= esp32-devkitc-32

.PHONY: all asm emit clean

all: esp32-devkitc-32.S

asm: esp32-devkitc-32.S

esp32-devkitc-32.S: esp32-devkitc-32.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: esp32-devkitc-32.jbo
	$(JBOCC) --emit $<

clean:
	rm -f esp32-devkitc-32.S esp32-devkitc-32.o esp32-devkitc-32.elf esp32-devkitc-32.bin
```
