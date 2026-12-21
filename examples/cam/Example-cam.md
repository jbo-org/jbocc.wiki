> [Examples Index](Examples) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# ESP32-S3 Camera Capture (OV2640 + LCD_CAM + GDMA)

[cam.jbo](#source-camjbo) is a bare-metal **ESP32-S3** (`Xtensa LX7`) firmware example that initializes an OV2640 camera module using configurable GPIO pins, captures a QQVGA (`160x120`) YUV422 frame into internal SRAM via `LCD_CAM` DVP + `GDMA` RX channel 0, and streams the luminance channel over UART0 as a standard binary PGM (`P5`) image (`P5\n160 120\n255\n` + 19,200 bytes).

No board pinout is hardcoded in the compiler: edit the pin variables at the top of [cam.jbo](#source-camjbo) to match your board.

## Board pinouts

| Signal | Freenove ESP32-S3-WROOM CAM / ESP32-S3-EYE | Seeed Studio XIAO ESP32S3 Sense |
|---|---:|---:|
| `siod` (SDA) | 4 | 40 |
| `sioc` (SCL) | 5 | 39 |
| `xclk` | 15 | 10 |
| `pclk` | 13 | 13 |
| `vsync` | 6 | 38 |
| `href` | 7 | 47 |
| `d0` (Y2) | 11 | 15 |
| `d1` (Y3) | 9 | 17 |
| `d2` (Y4) | 8 | 18 |
| `d3` (Y5) | 10 | 16 |
| `d4` (Y6) | 12 | 14 |
| `d5` (Y7) | 18 | 12 |
| `d6` (Y8) | 17 | 11 |
| `d7` (Y9) | 16 | 48 |

You can also issue custom SCCB register writes after `.cam .sccb(...)` or `.cam .init(...)` using `.cam .reg(addr, reg, val).` (for example, `.cam .reg(48, 255, 1).` to select OV2640 Bank 1), or wrap `.cam .capture().` and `.delay(2000).` inside `rapli. ... fanmo rapli.` to capture continuously.

## Build and inspect

Requires Espressif's `xtensa-esp32s3-elf-gcc` (override with `JBOCC_XTENSA_CC`) and `esptool` v5 (`JBOCC_ESPTOOL`) on `PATH`.

From the repository root:

```sh
jbocc --emit examples/cam/cam.jbo
jbocc --target esp32-s3 -S examples/cam/cam.jbo -o cam.S
jbocc --target esp32-s3 examples/cam/cam.jbo -o cam.bin
esptool --chip esp32s3 image-info cam.bin
```

Or use the local [Makefile](#makefile) from `examples/cam`:

```sh
make                          # build cam.bin for esp32-s3
make asm                      # emit Xtensa LX7 cam.S
make emit                     # inspect operation listing
make info                     # run esptool image-info
make flash PORT=/dev/ttyUSB0  # flash at offset 0x0
make clean
```

Expected `--emit` listing:

```text
CAM_SCCB 4 5
CAM_SYNC 15 13 6 7
CAM_DATA 11 9 8 10 12 18 17 16
CAM_INIT 10
CAM_CAPTURE
```

## Flashing and capturing output

**Flashing replaces the existing bootloader at offset `0x0`.** Back up the board first. Use a compatible 4 MB+ ESP32-S3 board with 40 MHz DIO flash and an OV2640 DVP camera, without secure boot or flash encryption. Never flash the `.elf` or `.o` file.

```sh
esptool --chip esp32s3 --port /dev/ttyUSB0 write-flash 0x0 cam.bin
```

Open UART0 at 115200 baud, 8N1, and reset the board. After the ROM boot log, the firmware transmits the `P5\n160 120\n255\n` header followed by 19,200 grayscale pixel bytes. Physical hardware capture remains unverified. See the [ESP32 hardware and camera reference](Language-Specification).

## Source (`cam.jbo`)

```jbo
# ESP32-S3 OV2640 camera capture (QQVGA 160x120 grayscale PGM over UART0).
# Edit the pin variables below for your board (no hardcoded board pinout).
# Shown: Freenove ESP32-S3-WROOM CAM / ESP32-S3-EYE.
# See README.md for Seeed Studio XIAO ESP32S3 Sense and custom pinouts.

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

all: cam.bin

cam.bin: cam.jbo
	$(JBOCC) --target esp32-s3 $< -o $@

asm: cam.S

cam.S: cam.jbo
	$(JBOCC) --target esp32-s3 -S $< -o $@

emit: cam.jbo
	$(JBOCC) --emit $<

info: cam.bin
	$(ESPTOOL) --chip esp32s3 image-info $<

flash: cam.bin
	$(ESPTOOL) --chip esp32s3 --port $(PORT) write-flash 0x0 $<

clean:
	rm -f cam.S cam.o cam.elf cam.bin
```
