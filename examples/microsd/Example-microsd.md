> [Examples Index](Examples) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# Adafruit MicroSD Card Breakout Board+ [ADA254]

This example targets the **Adafruit MicroSD Card Breakout Board+ [ADA254]** (5V-ready SPI microSD breakout with onboard 74HC4050 level shifter and 3.3V regulator).

## Pinout

| ADA254 Pin | Function | Typical `esp32-d1-mini` / `esp32` (VSPI) | Typical `esp32-s3` | Typical `rp2040` | Typical `uno-r3` |
|---|---|---|---|---|---|
| `5V` | 5V power input (onboard 3.3V regulator) | `5V` (or use `3V` for 3.3V logic) | `5V` / `3V` | `VBUS` / `3V3` | `5V` |
| `3V` | 3.3V regulator output / input | `3V3` | `3V3` | `3V3` | — |
| `GND` | Ground | `GND` | `GND` | `GND` | `GND` |
| `CLK` | SPI Clock (SCK) | GPIO `18` | GPIO `12` | GPIO `2` | `D13` (`13`) |
| `DO` | SPI Data Out (MISO) | GPIO `19` | GPIO `13` | GPIO `4` | `D12` (`12`) |
| `DI` | SPI Data In (MOSI) | GPIO `23` | GPIO `11` | GPIO `3` | `D11` (`11`) |
| `CS` | SPI Chip Select (active low) | GPIO `5` | GPIO `10` | GPIO `5` | `D10` (`10`) |
| `CD` | Card Detect (optional) | Any free GPIO | Any free GPIO | Any free GPIO | Any free GPIO |

## Usage

```sh
# Inspect emitted GPIO operations
jbocc --emit examples/microsd/microsd.jbo

# Emit assembly for Type-C D1 Mini NodeMCU ESP32
jbocc --target esp32-d1-mini -S examples/microsd/microsd.jbo -o microsd.S

# Build firmware image
make
```

See the [examples index](Examples) and the [language reference](Language-Specification).

## Source (`microsd.jbo`)

```jbo
# Adafruit MicroSD Card Breakout Board+ [ADA254] SPI CS / bus wiring check
# Default pinout for esp32-d1-mini (ESP32-WROOM-32 VSPI): CS=5, CLK=18, MOSI/DI=23, MISO/DO=19
cs = 5.
clk = 18.
mosi = 23.
minde .gpio .output be cs fanmo minde.
minde .gpio .output be clk fanmo minde.
minde .gpio .output be mosi fanmo minde.
minde .gpio .high be cs fanmo minde.
minde .delay be 10 fanmo minde.
rapli.
    minde .gpio .low be cs fanmo minde.
    minde .delay be 1 fanmo minde.
    minde .gpio .high be cs fanmo minde.
    minde .delay be 500 fanmo minde.
fanmo rapli.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
TARGET ?= esp32-d1-mini
CHIP ?= esp32
ESPTOOL ?= esptool
PORT ?= /dev/ttyUSB0

.PHONY: all asm emit info flash clean

all: microsd.bin

microsd.bin: microsd.jbo
	$(JBOCC) --target $(TARGET) $< -o $@

asm: microsd.S

microsd.S: microsd.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: microsd.jbo
	$(JBOCC) --emit $<

info: microsd.bin
	$(ESPTOOL) --chip $(CHIP) image-info $<

flash: microsd.bin
	$(ESPTOOL) --chip $(CHIP) --port $(PORT) write-flash 0x0 $<

clean:
	rm -f microsd.S microsd.o microsd.elf microsd.bin
```
