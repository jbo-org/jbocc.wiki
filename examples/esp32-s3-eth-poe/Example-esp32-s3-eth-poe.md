> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# ESP32-S3 Ethernet PoE (`esp32-s3-eth-poe`)

S3 PoE camera + RJ45 capture demo.

```sh
jbocc --emit examples/esp32-s3-eth-poe/esp32-s3-eth-poe.jbo
jbocc --target esp32-s3-eth-poe -S examples/esp32-s3-eth-poe/esp32-s3-eth-poe.jbo -o esp32-s3-eth-poe.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`esp32-s3-eth-poe.jbo`)

```jbo
# ESP32-S3 Ethernet PoE — S3 PoE camera + RJ45 capture demo
minde .cam .sccb be 4, 5 fanmo minde.
minde .cam .sync be 15, 13, 6, 7 fanmo minde.
minde .cam .data be 11, 9, 8, 10, 12, 18, 17, 16 fanmo minde.
minde .cam .init be 10 fanmo minde.
minde .cam .capture fanmo minde.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
TARGET ?= esp32-s3-eth-poe

.PHONY: all asm emit clean

all: esp32-s3-eth-poe.S

asm: esp32-s3-eth-poe.S

esp32-s3-eth-poe.S: esp32-s3-eth-poe.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: esp32-s3-eth-poe.jbo
	$(JBOCC) --emit $<

clean:
	rm -f esp32-s3-eth-poe.S esp32-s3-eth-poe.o esp32-s3-eth-poe.elf esp32-s3-eth-poe.bin
```
