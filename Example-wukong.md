> [Examples Index](Examples) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# ELECFREAKS micro:bit Wukong Expansion Board

[wukong.jbo](#source-wukongjbo) drives the onboard servo (`S0..S7`) and DC motor (`M1..M2`) controller over I2C (`0x10`) on the **ELECFREAKS Wukong Expansion Board** with BBC micro:bit (nRF52833 ARM Cortex-M4).

## Build

Requires `arm-none-eabi-gcc` (`JBOCC_ARM_CC`) for ELF linking; assembly emission and `--emit` work with `jbocc` alone.

```sh
make emit
make asm
make
make clean
```

See the [hardware reference](Language-Specification).

## Source (`wukong.jbo`)

```text
# ELECFREAKS micro:bit Wukong Expansion Board demo.
# Drives servo S0 to 90 deg, S1 to 45 deg, motor M1 forward at 60%, M2 reverse at -40%.

.servo .set(0, 90).
.servo .set(1, 45).
.motor .set(1, 60).
.motor .set(2, -40).
.delay(1000).
.motor .set(1, 0).
.motor .set(2, 0).
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)

.PHONY: all asm emit clean

all: wukong.elf

wukong.elf: wukong.jbo
	$(JBOCC) --target microbit-wukong $< -o $@

asm: wukong.S

wukong.S: wukong.jbo
	$(JBOCC) --target microbit-wukong -S $< -o $@

emit: wukong.jbo
	$(JBOCC) --emit $<

clean:
	rm -f wukong.S wukong.o wukong.elf
```
