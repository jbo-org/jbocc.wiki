> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# ThinkNode M2 LoRa (`thinknode-m2`)

ThinkNode M2 SX1262 915 MHz LoRa init + I2C OLED.

```sh
jbocc --emit examples/thinknode-m2/thinknode-m2.jbo
jbocc --target thinknode-m2 -S examples/thinknode-m2/thinknode-m2.jbo -o thinknode-m2.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`thinknode-m2.jbo`)

```jbo
# ThinkNode M2 LoRa — ThinkNode M2 SX1262 915 MHz LoRa init + I2C OLED
minde .lora .spi be 9, 10, 11, 8, 12, 13, 14 fanmo minde.
minde .lora .init be 915 fanmo minde.
minde .lora .tx be 131, 0 fanmo minde.
minde .display .i2c be 17, 18 fanmo minde.
minde .display .init be 0 fanmo minde.
minde .display .clear be 0 fanmo minde.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
TARGET ?= thinknode-m2

.PHONY: all asm emit clean

all: thinknode-m2.S

asm: thinknode-m2.S

thinknode-m2.S: thinknode-m2.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: thinknode-m2.jbo
	$(JBOCC) --emit $<

clean:
	rm -f thinknode-m2.S thinknode-m2.o thinknode-m2.elf thinknode-m2.bin
```
