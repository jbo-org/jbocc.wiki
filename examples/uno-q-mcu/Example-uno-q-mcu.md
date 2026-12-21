> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# Arduino UNO Q MCU (`uno-q-mcu`)

STM32U585 PA5 status LED blink.

```sh
jbocc --emit examples/uno-q-mcu/uno-q-mcu.jbo
jbocc --target uno-q-mcu -S examples/uno-q-mcu/uno-q-mcu.jbo -o uno-q-mcu.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`uno-q-mcu.jbo`)

```jbo
# Arduino UNO Q MCU — STM32U585 PA5 status LED blink
pa5 = 5.
minde .gpio .output be pa5 fanmo minde.
rapli.
minde .gpio .high be pa5 fanmo minde.
minde .delay be 400 fanmo minde.
minde .gpio .low be pa5 fanmo minde.
minde .delay be 400 fanmo minde.
fanmo rapli.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
TARGET ?= uno-q-mcu

.PHONY: all asm emit clean

all: uno-q-mcu.S

asm: uno-q-mcu.S

uno-q-mcu.S: uno-q-mcu.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: uno-q-mcu.jbo
	$(JBOCC) --emit $<

clean:
	rm -f uno-q-mcu.S uno-q-mcu.o uno-q-mcu.elf uno-q-mcu.bin
```
