> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# ESP32-C3 (`esp32-c3`)

ESP32-C3 RV32IMC GPIO 3 blink.

```sh
jbocc --emit examples/esp32-c3/esp32-c3.jbo
jbocc --target esp32-c3 -S examples/esp32-c3/esp32-c3.jbo -o esp32-c3.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`esp32-c3.jbo`)

```text
# ESP32-C3 — ESP32-C3 RV32IMC GPIO 3 blink
led = 3.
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
TARGET ?= esp32-c3

.PHONY: all asm emit clean

all: esp32-c3.S

asm: esp32-c3.S

esp32-c3.S: esp32-c3.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: esp32-c3.jbo
	$(JBOCC) --emit $<

clean:
	rm -f esp32-c3.S esp32-c3.o esp32-c3.elf esp32-c3.bin
```
