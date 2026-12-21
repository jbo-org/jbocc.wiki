> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# Arduino Nano ESP32 (`nano-esp32`)

Nano ESP32 [ABX00083] onboard LED GPIO 48 blink.

```sh
jbocc --emit examples/nano-esp32/nano-esp32.jbo
jbocc --target nano-esp32 -S examples/nano-esp32/nano-esp32.jbo -o nano-esp32.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`nano-esp32.jbo`)

```jbo
# Arduino Nano ESP32 — Nano ESP32 [ABX00083] onboard LED GPIO 48 blink
led = 48.
minde .gpio .output be led fanmo minde.
rapli.
minde .gpio .high be led fanmo minde.
minde .delay be 250 fanmo minde.
minde .gpio .low be led fanmo minde.
minde .delay be 250 fanmo minde.
fanmo rapli.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
TARGET ?= nano-esp32

.PHONY: all asm emit clean

all: nano-esp32.S

asm: nano-esp32.S

nano-esp32.S: nano-esp32.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: nano-esp32.jbo
	$(JBOCC) --emit $<

clean:
	rm -f nano-esp32.S nano-esp32.o nano-esp32.elf nano-esp32.bin
```
