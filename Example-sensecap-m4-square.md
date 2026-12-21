> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# SenseCAP M4 Square (`sensecap-m4-square`)

LoRaWAN x86-64 edge gateway EU/US channel math.

```sh
jbocc --emit examples/sensecap-m4-square/sensecap-m4-square.jbo
jbocc --target sensecap-m4-square -S examples/sensecap-m4-square/sensecap-m4-square.jbo -o sensecap-m4-square.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`sensecap-m4-square.jbo`)

```text
# SenseCAP M4 Square — LoRaWAN x86-64 edge gateway EU/US channel math
mi cusku lu sensecap square lorawan gateway li'u.
915.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
TARGET ?= sensecap-m4-square

.PHONY: all asm emit clean

all: sensecap-m4-square.S

asm: sensecap-m4-square.S

sensecap-m4-square.S: sensecap-m4-square.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: sensecap-m4-square.jbo
	$(JBOCC) --emit $<

clean:
	rm -f sensecap-m4-square.S sensecap-m4-square.o sensecap-m4-square.elf sensecap-m4-square.bin
```
