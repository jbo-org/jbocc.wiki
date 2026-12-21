> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# Raspberry Pi ARMv7 (`rpi-armv7`)

Pi 2 / 3 / 4 / Zero 2 W ARMv7 32-bit Linux check.

```sh
jbocc --emit examples/rpi-armv7/rpi-armv7.jbo
jbocc --target rpi-armv7 -S examples/rpi-armv7/rpi-armv7.jbo -o rpi-armv7.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`rpi-armv7.jbo`)

```text
# Raspberry Pi ARMv7 — Pi 2 / 3 / 4 / Zero 2 W ARMv7 32-bit Linux check
mi cusku lu raspberry pi arm seven linux li'u.
40.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
TARGET ?= rpi-armv7

.PHONY: all asm emit clean

all: rpi-armv7.S

asm: rpi-armv7.S

rpi-armv7.S: rpi-armv7.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: rpi-armv7.jbo
	$(JBOCC) --emit $<

clean:
	rm -f rpi-armv7.S rpi-armv7.o rpi-armv7.elf rpi-armv7.bin
```
