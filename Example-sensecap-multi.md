> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# SenseCAP Multi (`sensecap-multi`)

ARM64 PoE multi-server LoRaWAN gateway check.

```sh
jbocc --emit examples/sensecap-multi/sensecap-multi.jbo
jbocc --target sensecap-multi -S examples/sensecap-multi/sensecap-multi.jbo -o sensecap-multi.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`sensecap-multi.jbo`)

```text
# SenseCAP Multi — ARM64 PoE multi-server LoRaWAN gateway check
mi cusku lu sensecap multi poe lorawan gateway li'u.
868.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
TARGET ?= sensecap-multi

.PHONY: all asm emit clean

all: sensecap-multi.S

asm: sensecap-multi.S

sensecap-multi.S: sensecap-multi.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: sensecap-multi.jbo
	$(JBOCC) --emit $<

clean:
	rm -f sensecap-multi.S sensecap-multi.o sensecap-multi.elf sensecap-multi.bin
```
