> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# RAKwireless RAK4631 (`rak4631`)

nRF52840 + SX1262 915 MHz LoRa init & TX.

```sh
jbocc --emit examples/rak4631/rak4631.jbo
jbocc --target rak4631 -S examples/rak4631/rak4631.jbo -o rak4631.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`rak4631.jbo`)

```jbo
# RAKwireless RAK4631 — nRF52840 + SX1262 915 MHz LoRa init & TX
minde .lora .spi be 43, 44, 45, 42, 38, 46, 47 fanmo minde.
minde .lora .init be 915 fanmo minde.
minde .lora .tx be 131, 0 fanmo minde.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
TARGET ?= rak4631

.PHONY: all asm emit clean

all: rak4631.S

asm: rak4631.S

rak4631.S: rak4631.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: rak4631.jbo
	$(JBOCC) --emit $<

clean:
	rm -f rak4631.S rak4631.o rak4631.elf rak4631.bin
```
