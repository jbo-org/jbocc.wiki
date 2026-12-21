> [Examples Index](Examples) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# Arduino UNO R4 WiFi 12x8 LED Matrix

[uno-r4-matrix.jbo](#source-unor4matrixjbo) drives the onboard 12×8 LED matrix on the **Arduino UNO R4 WiFi [ABX00087]** (Renesas RA4M1 ARM Cortex-M4F, 48 MHz).

## Build

Requires `arm-none-eabi-gcc` (`JBOCC_ARM_CC`) for ELF linking; assembly emission works with `jbocc` alone.

```sh
make emit
make asm
make
make clean
```

Other onboard UNO R4 WiFi hardware (ESP32-S3 Wi-Fi/BLE bridge, CAN, 12-bit DAC, OPAMP, Qwiic) is documented in the [hardware reference](Language-Specification).

## Source (`uno-r4-matrix.jbo`)

```jbo
# Arduino UNO R4 WiFi (Renesas RA4M1) 12x8 LED Matrix demo.

minde .matrix .clear fanmo minde.
minde .matrix .set be 0, 0, 1 fanmo minde.
minde .matrix .set be 3, 5, 1 fanmo minde.
minde .matrix .set be 3, 6, 1 fanmo minde.
minde .matrix .set be 4, 5, 1 fanmo minde.
minde .matrix .set be 4, 6, 1 fanmo minde.
minde .matrix .set be 7, 11, 1 fanmo minde.
minde .matrix .show fanmo minde.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)

.PHONY: all asm emit clean

all: uno-r4-matrix.elf

uno-r4-matrix.elf: uno-r4-matrix.jbo
	$(JBOCC) --target uno-r4-wifi $< -o $@

asm: uno-r4-matrix.S

uno-r4-matrix.S: uno-r4-matrix.jbo
	$(JBOCC) --target uno-r4-wifi -S $< -o $@

emit: uno-r4-matrix.jbo
	$(JBOCC) --emit $<

clean:
	rm -f uno-r4-matrix.S uno-r4-matrix.o uno-r4-matrix.elf
```
