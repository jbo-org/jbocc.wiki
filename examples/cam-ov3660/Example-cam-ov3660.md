> [Examples Index](Examples) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# ESP32-S3-N16R8 OV3660 Camera + External Antenna

[cam-ov3660.jbo](#source-camov3660jbo) targets the **ESP32-S3-N16R8** (16 MB Flash, 8 MB Octal PSRAM) camera board with an **OV3660** sensor (16-bit SCCB register addressing, 7-bit address `0x3c` / write `0x78`) and an external antenna RF switch.

## Build

```sh
make emit
make asm
make              # builds cam-ov3660.bin with --flash-size 16MB
make clean
```

Edit `ant_sw` and camera pin variables in [cam-ov3660.jbo](#source-camov3660jbo) to match your board. See the [hardware reference](Language-Specification).

## Source (`cam-ov3660.jbo`)

```jbo
# ESP32-S3-N16R8 CAM with OV3660 sensor and external antenna switch.
# 16MB Flash, 8MB Octal PSRAM. Pins are configurable for your board.

ant_sw = 21.
minde .antenna .mode be ant_sw, 1 fanmo minde.

siod = 4.
sioc = 5.
xclk = 15.
pclk = 13.
vsync = 6.
href = 7.
d0 = 11.
d1 = 9.
d2 = 8.
d3 = 10.
d4 = 12.
d5 = 18.
d6 = 17.
d7 = 16.

minde .cam .sensor be 3660 fanmo minde.
minde .cam .sccb be siod, sioc fanmo minde.
minde .cam .sync be xclk, pclk, vsync, href fanmo minde.
minde .cam .data be d0, d1, d2, d3, d4, d5, d6, d7 fanmo minde.
minde .cam .init be 10 fanmo minde.
minde .cam .capture fanmo minde.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
ESPTOOL ?= esptool
PORT ?= /dev/ttyUSB0

.PHONY: all asm emit info flash clean

all: cam-ov3660.bin

cam-ov3660.bin: cam-ov3660.jbo
	$(JBOCC) --target esp32-s3-n16r8 $< -o $@

asm: cam-ov3660.S

cam-ov3660.S: cam-ov3660.jbo
	$(JBOCC) --target esp32-s3-n16r8 -S $< -o $@

emit: cam-ov3660.jbo
	$(JBOCC) --emit $<

info: cam-ov3660.bin
	$(ESPTOOL) --chip esp32s3 image-info $<

flash: cam-ov3660.bin
	$(ESPTOOL) --chip esp32s3 --port $(PORT) write-flash 0x0 $<

clean:
	rm -f cam-ov3660.S cam-ov3660.o cam-ov3660.elf cam-ov3660.bin
```
