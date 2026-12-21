> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# ESP32-2432S028R (CYD) (`esp32-2432s028r`)

Cheap Yellow Display 2.8" ILI9341 backlight GPIO 21 + RGB red GPIO 4.

```sh
jbocc --emit examples/esp32-2432s028r/esp32-2432s028r.jbo
jbocc --target esp32-2432s028r -S examples/esp32-2432s028r/esp32-2432s028r.jbo -o esp32-2432s028r.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`esp32-2432s028r.jbo`)

```jbo
# ESP32-2432S028R (CYD) — Cheap Yellow Display 2.8" ILI9341 backlight GPIO 21 + RGB red GPIO 4
bl = 21.
red = 4.
minde .gpio .output be bl fanmo minde.
minde .gpio .output be red fanmo minde.
minde .gpio .high be bl fanmo minde.
rapli.
minde .gpio .high be red fanmo minde.
minde .delay be 500 fanmo minde.
minde .gpio .low be red fanmo minde.
minde .delay be 500 fanmo minde.
fanmo rapli.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
TARGET ?= esp32-2432s028r

.PHONY: all asm emit clean

all: esp32-2432s028r.S

asm: esp32-2432s028r.S

esp32-2432s028r.S: esp32-2432s028r.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: esp32-2432s028r.jbo
	$(JBOCC) --emit $<

clean:
	rm -f esp32-2432s028r.S esp32-2432s028r.o esp32-2432s028r.elf esp32-2432s028r.bin
```
