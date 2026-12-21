> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# ESP32-DevKitC-32 (`esp32-devkitc-32`)

DevKitC-32 30-pin terminal shield GPIO 16/17 alternating.

```sh
jbocc --emit examples/esp32-devkitc-32/esp32-devkitc-32.jbo
jbocc --target esp32-devkitc-32 -S examples/esp32-devkitc-32/esp32-devkitc-32.jbo -o esp32-devkitc-32.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`esp32-devkitc-32.jbo`)

```text
# ESP32-DevKitC-32 — DevKitC-32 30-pin terminal shield GPIO 16/17 alternating
a = 16.
b = 17.
.gpio .output(a).
.gpio .output(b).
rapli.
.gpio .high(a).
.gpio .low(b).
.delay(250).
.gpio .low(a).
.gpio .high(b).
.delay(250).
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
