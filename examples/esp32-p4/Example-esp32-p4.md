> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# ESP32-P4-WIFI6-DEV-KIT (`esp32-p4`)

ESP32-P4 400 MHz RV32IMACF high-pin GPIO 40 blink.

```sh
jbocc --emit examples/esp32-p4/esp32-p4.jbo
jbocc --target esp32-p4 -S examples/esp32-p4/esp32-p4.jbo -o esp32-p4.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`esp32-p4.jbo`)

```jbo
# ESP32-P4-WIFI6-DEV-KIT — ESP32-P4 400 MHz RV32IMACF high-pin GPIO 40 blink
led = 40.
minde .gpio .output be led fanmo minde.
rapli.
minde .gpio .high be led fanmo minde.
minde .delay be 500 fanmo minde.
minde .gpio .low be led fanmo minde.
minde .delay be 500 fanmo minde.
fanmo rapli.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
TARGET ?= esp32-p4

.PHONY: all asm emit clean

all: esp32-p4.S

asm: esp32-p4.S

esp32-p4.S: esp32-p4.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: esp32-p4.jbo
	$(JBOCC) --emit $<

clean:
	rm -f esp32-p4.S esp32-p4.o esp32-p4.elf esp32-p4.bin
```
