> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# ESP32-WROOM-32 (`esp32`)

ESP32-WROOM-32 GPIO 2 onboard LED blink.

```sh
jbocc --emit examples/esp32/esp32.jbo
jbocc --target esp32 -S examples/esp32/esp32.jbo -o esp32.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`esp32.jbo`)

```text
# ESP32-WROOM-32 — ESP32-WROOM-32 GPIO 2 onboard LED blink
led = 2.
.gpio .output(led).
rapli.
.gpio .high(led).
.delay(500).
.gpio .low(led).
.delay(500).
fanmo rapli.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
TARGET ?= esp32

.PHONY: all asm emit clean

all: esp32.S

asm: esp32.S

esp32.S: esp32.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: esp32.jbo
	$(JBOCC) --emit $<

clean:
	rm -f esp32.S esp32.o esp32.elf esp32.bin
```
