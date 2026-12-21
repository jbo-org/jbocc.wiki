> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# D1 Mini ESP8266 Type-C (`esp8266-d1-mini`)

D1 Mini Type-C D4/D2 dual-pin toggle.

```sh
jbocc --emit examples/esp8266-d1-mini/esp8266-d1-mini.jbo
jbocc --target esp8266-d1-mini -S examples/esp8266-d1-mini/esp8266-d1-mini.jbo -o esp8266-d1-mini.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`esp8266-d1-mini.jbo`)

```jbo
# D1 Mini ESP8266 Type-C — D1 Mini Type-C D4/D2 dual-pin toggle
led = 2.
d2 = 4.
minde .gpio .output be led fanmo minde.
minde .gpio .output be d2 fanmo minde.
rapli.
minde .gpio .high be led fanmo minde.
minde .gpio .low be d2 fanmo minde.
minde .delay be 300 fanmo minde.
minde .gpio .low be led fanmo minde.
minde .gpio .high be d2 fanmo minde.
minde .delay be 300 fanmo minde.
fanmo rapli.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
TARGET ?= esp8266-d1-mini

.PHONY: all asm emit clean

all: esp8266-d1-mini.S

asm: esp8266-d1-mini.S

esp8266-d1-mini.S: esp8266-d1-mini.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: esp8266-d1-mini.jbo
	$(JBOCC) --emit $<

clean:
	rm -f esp8266-d1-mini.S esp8266-d1-mini.o esp8266-d1-mini.elf esp8266-d1-mini.bin
```
