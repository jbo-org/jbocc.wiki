> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# Freenove ESP8266 (`esp8266`)

ESP8266 onboard LED (GPIO 2) blink @ 160 MHz.

```sh
jbocc --emit examples/esp8266/esp8266.jbo
jbocc --target esp8266 -S examples/esp8266/esp8266.jbo -o esp8266.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`esp8266.jbo`)

```text
# Freenove ESP8266 — ESP8266 onboard LED (GPIO 2) blink @ 160 MHz
led = 2.
.gpio .output(led).
rapli.
.gpio .high(led).
.delay(400).
.gpio .low(led).
.delay(400).
fanmo rapli.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
TARGET ?= esp8266

.PHONY: all asm emit clean

all: esp8266.S

asm: esp8266.S

esp8266.S: esp8266.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: esp8266.jbo
	$(JBOCC) --emit $<

clean:
	rm -f esp8266.S esp8266.o esp8266.elf esp8266.bin
```
