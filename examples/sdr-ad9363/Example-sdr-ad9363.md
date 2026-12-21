> [Examples Index](Examples) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# 7010 AD9363 SDR Development Board

[sdr-ad9363.jbo](#source-sdrad9363jbo) targets the **XC7Z010CLG400 + AD9363ABCZ** SDR board (Zynq-7010 dual ARM Cortex-A9 + FPGA fabric, 512 MB DDR3, 32 MB QSPI). It initializes PS7 UART0, XGPIOPS, and PS7 SPI0 to configure the AD9363 RF transceiver (`70..6000` MHz).

## Build

Requires `arm-none-eabi-gcc` (`JBOCC_ARM_CC`) for ELF linking; assembly emission works with `jbocc` alone.

```sh
make emit
make asm
make
make clean
```

See the [hardware reference](Language-Specification).

## Source (`sdr-ad9363.jbo`)

```jbo
# 7010 AD9363 SDR Board (Xilinx XC7Z010CLG400 + AD9363ABCZ).
# Initialize AD9363 transceiver to 2400 MHz and write a sample register.

minde .rf .init be 2400 fanmo minde.
minde .rf .reg be 16, 1 fanmo minde.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)

.PHONY: all asm emit clean

all: sdr-ad9363.elf

sdr-ad9363.elf: sdr-ad9363.jbo
	$(JBOCC) --target zynq-7010 $< -o $@

asm: sdr-ad9363.S

sdr-ad9363.S: sdr-ad9363.jbo
	$(JBOCC) --target zynq-7010 -S $< -o $@

emit: sdr-ad9363.jbo
	$(JBOCC) --emit $<

clean:
	rm -f sdr-ad9363.S sdr-ad9363.o sdr-ad9363.elf
```
