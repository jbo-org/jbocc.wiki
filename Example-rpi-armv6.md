> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# Raspberry Pi ARMv6 (`rpi-armv6`)

Pi 1 / Zero / Zero W ARMv6 32-bit Linux check.

```sh
jbocc --emit examples/rpi-armv6/rpi-armv6.jbo
jbocc --target rpi-armv6 -S examples/rpi-armv6/rpi-armv6.jbo -o rpi-armv6.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`rpi-armv6.jbo`)

```text
# Raspberry Pi ARMv6 — Pi 1 / Zero / Zero W ARMv6 32-bit Linux check
mi cusku lu raspberry pi zero arm six li'u.
40.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
TARGET ?= rpi-armv6

.PHONY: all asm emit clean

all: rpi-armv6.S

asm: rpi-armv6.S

rpi-armv6.S: rpi-armv6.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: rpi-armv6.jbo
	$(JBOCC) --emit $<

clean:
	rm -f rpi-armv6.S rpi-armv6.o rpi-armv6.elf rpi-armv6.bin
```
