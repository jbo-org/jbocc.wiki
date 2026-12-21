> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# KLAYERS ESP32-P4 Ethernet (`klayers-p4-eth`)

KLAYERS P4 100 Mbps RJ45 status GPIO 32 blink.

```sh
jbocc --emit examples/klayers-p4-eth/klayers-p4-eth.jbo
jbocc --target klayers-p4-eth -S examples/klayers-p4-eth/klayers-p4-eth.jbo -o klayers-p4-eth.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`klayers-p4-eth.jbo`)

```jbo
# KLAYERS ESP32-P4 Ethernet — KLAYERS P4 100 Mbps RJ45 status GPIO 32 blink
eth_led = 32.
minde .gpio .output be eth_led fanmo minde.
rapli.
minde .gpio .high be eth_led fanmo minde.
minde .delay be 300 fanmo minde.
minde .gpio .low be eth_led fanmo minde.
minde .delay be 300 fanmo minde.
fanmo rapli.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
TARGET ?= klayers-p4-eth

.PHONY: all asm emit clean

all: klayers-p4-eth.S

asm: klayers-p4-eth.S

klayers-p4-eth.S: klayers-p4-eth.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: klayers-p4-eth.jbo
	$(JBOCC) --emit $<

clean:
	rm -f klayers-p4-eth.S klayers-p4-eth.o klayers-p4-eth.elf klayers-p4-eth.bin
```
