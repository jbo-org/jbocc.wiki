> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# Nordic nRF54L15-DK (`nrf54l15-dk`)

nRF54L15 Cortex-M33 @ 128 MHz P1.10 LED blink.

```sh
jbocc --emit examples/nrf54l15-dk/nrf54l15-dk.jbo
jbocc --target nrf54l15-dk -S examples/nrf54l15-dk/nrf54l15-dk.jbo -o nrf54l15-dk.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`nrf54l15-dk.jbo`)

```jbo
# Nordic nRF54L15-DK — nRF54L15 Cortex-M33 @ 128 MHz P1.10 LED blink
led = 10.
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
TARGET ?= nrf54l15-dk

.PHONY: all asm emit clean

all: nrf54l15-dk.S

asm: nrf54l15-dk.S

nrf54l15-dk.S: nrf54l15-dk.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: nrf54l15-dk.jbo
	$(JBOCC) --emit $<

clean:
	rm -f nrf54l15-dk.S nrf54l15-dk.o nrf54l15-dk.elf nrf54l15-dk.bin
```
