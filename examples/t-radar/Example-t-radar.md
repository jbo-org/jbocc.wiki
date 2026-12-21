> [Examples Index](Examples) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# LILYGO T-Radar V1.0 (Acconeer A121 PCR)

This example targets the **LILYGO T-Radar Pulsed Coherent Radar (PCR) Expansion Board** (Acconeer A121 60 GHz chip) wired over SPI to an ESP32 development board such as `esp32-devkitc-32`.

## Pinout (from T-Radar V1.0 PCB)

| T-Radar Pin | Function | Typical `esp32-devkitc-32` / `esp32` (VSPI) | Typical `esp32-s3` |
|---|---|---|---|
| `3V3` | 3.3V power input | `3V3` | `3V3` |
| `GND` | Ground | `GND` | `GND` |
| `CS` | SPI Chip Select (active low) | GPIO `5` | GPIO `10` |
| `CLK` | SPI Clock (SCK) | GPIO `18` | GPIO `12` |
| `MISO` | SPI Data Out (MISO) | GPIO `19` | GPIO `13` |
| `MOSI` | SPI Data In (MOSI) | GPIO `23` | GPIO `11` |
| `INTERRUPT` | Radar data-ready interrupt | GPIO `17` | GPIO `14` |
| `ENABLE` | Radar module enable (active high) | GPIO `16` | GPIO `15` |

## Usage

```sh
# Inspect emitted GPIO operations
jbocc --emit examples/t-radar/t-radar.jbo

# Emit assembly for ESP32-DevKitC-32
jbocc --target esp32-devkitc-32 -S examples/t-radar/t-radar.jbo -o t-radar.S

# Build firmware image
make
```

See the [examples index](Examples) and the [language reference](Language-Specification).

## Source (`t-radar.jbo`)

```jbo
# LILYGO T-Radar V1.0 (Acconeer A121 PCR) SPI enable & CS check
# Default pinout for esp32-devkitc-32 (ESP32-WROOM-32 VSPI): CS=5, CLK=18, MOSI=23, MISO=19, ENABLE=16
cs = 5.
clk = 18.
mosi = 23.
en = 16.
minde .gpio .output be en fanmo minde.
minde .gpio .output be cs fanmo minde.
minde .gpio .output be clk fanmo minde.
minde .gpio .output be mosi fanmo minde.
minde .gpio .high be cs fanmo minde.
minde .gpio .high be en fanmo minde.
minde .delay be 10 fanmo minde.
rapli.
    minde .gpio .low be cs fanmo minde.
    minde .delay be 1 fanmo minde.
    minde .gpio .high be cs fanmo minde.
    minde .delay be 250 fanmo minde.
fanmo rapli.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
TARGET ?= esp32-devkitc-32
CHIP ?= esp32
ESPTOOL ?= esptool
PORT ?= /dev/ttyUSB0

.PHONY: all asm emit info flash clean

all: t-radar.bin

t-radar.bin: t-radar.jbo
	$(JBOCC) --target $(TARGET) $< -o $@

asm: t-radar.S

t-radar.S: t-radar.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: t-radar.jbo
	$(JBOCC) --emit $<

info: t-radar.bin
	$(ESPTOOL) --chip $(CHIP) image-info $<

flash: t-radar.bin
	$(ESPTOOL) --chip $(CHIP) --port $(PORT) write-flash 0x0 $<

clean:
	rm -f t-radar.S t-radar.o t-radar.elf t-radar.bin
```
