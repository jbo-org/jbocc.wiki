> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# Hosyond ESP8266 NodeMCU ESP-12E (`esp8266-nodemcu`)

NodeMCU CP2102 ESP-12E D4 (GPIO 2) heartbeat.

```sh
jbocc --emit examples/esp8266-nodemcu/esp8266-nodemcu.jbo
jbocc --target esp8266-nodemcu -S examples/esp8266-nodemcu/esp8266-nodemcu.jbo -o esp8266-nodemcu.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`esp8266-nodemcu.jbo`)

```jbo
# Hosyond ESP8266 NodeMCU ESP-12E — NodeMCU CP2102 ESP-12E D4 (GPIO 2) heartbeat
d4 = 2.
minde .gpio .output be d4 fanmo minde.
rapli.
minde .gpio .high be d4 fanmo minde.
minde .delay be 150 fanmo minde.
minde .gpio .low be d4 fanmo minde.
minde .delay be 850 fanmo minde.
fanmo rapli.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
TARGET ?= esp8266-nodemcu

.PHONY: all asm emit clean

all: esp8266-nodemcu.S

asm: esp8266-nodemcu.S

esp8266-nodemcu.S: esp8266-nodemcu.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: esp8266-nodemcu.jbo
	$(JBOCC) --emit $<

clean:
	rm -f esp8266-nodemcu.S esp8266-nodemcu.o esp8266-nodemcu.elf esp8266-nodemcu.bin
```
