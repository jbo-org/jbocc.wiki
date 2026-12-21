> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# Raspberry Pi ARM64 (`rpi-arm64`)

Pi 3 / 4 / 5 / CM4 / CM5 AArch64 + CAN-Bus(FD) HAT check.

```sh
jbocc --emit examples/rpi-arm64/rpi-arm64.jbo
jbocc --target rpi-arm64 -S examples/rpi-arm64/rpi-arm64.jbo -o rpi-arm64.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`rpi-arm64.jbo`)

```text
# Raspberry Pi ARM64 — Pi 3 / 4 / 5 / CM4 / CM5 AArch64 + CAN-Bus(FD) HAT check
mi cusku lu raspberry pi arm sixty four li'u.
40.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
TARGET ?= rpi-arm64

.PHONY: all asm emit clean

all: rpi-arm64.S

asm: rpi-arm64.S

rpi-arm64.S: rpi-arm64.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: rpi-arm64.jbo
	$(JBOCC) --emit $<

clean:
	rm -f rpi-arm64.S rpi-arm64.o rpi-arm64.elf rpi-arm64.bin
```
