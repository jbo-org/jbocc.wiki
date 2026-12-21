> [Examples Index](Examples) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# ESP32-C6 / C5 / C3 Display Example

[display.jbo](#source-displayjbo) drives standard **ST7789** (`240x240` SPI), **ILI9341** (`240x320` SPI), or **SSD1306** (`128x64` I2C OLED) displays using configurable GPIO pins.

## Supported display types

| Type ID | Controller | Interface | Resolution |
|---:|---|---|---|
| `0` | SSD1306 | I2C (`.display .i2c(sda, scl).`) | 128 × 64 (1-bit) |
| `1` | ST7789 | SPI (`.display .spi(sclk, mosi, cs, dc, rst).`) | 240 × 240 (RGB565) |
| `2` | ILI9341 | SPI (`.display .spi(sclk, mosi, cs, dc, rst).`) | 240 × 320 (RGB565) |

## Build

```sh
make emit
make TARGET=esp32-c6 asm
make TARGET=esp32-c6
make TARGET=esp32-c5 asm
make clean
```

See the [ESP32 hardware reference](Language-Specification).

## Source (`display.jbo`)

```jbo
# Standard ESP32-C6 SPI ST7789 (240x240) display example.
# For SSD1306 (128x64 I2C OLED), use .display .i2c(sda, scl). and .display .init(0).
# For ILI9341 (240x320 SPI TFT), use .display .init(2).

sclk = 18.
mosi = 19.
cs = 20.
dc = 21.
rst = 22.

minde .display .spi be sclk, mosi, cs, dc, rst fanmo minde.
minde .display .init be 1 fanmo minde.
minde .display .clear be 0 fanmo minde.
minde .display .rect be 40, 40, 160, 160, 63488 fanmo minde.
minde .display .pixel be 120, 120, 65535 fanmo minde.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
TARGET ?= esp32-c6
CHIP := $(subst -,,$(TARGET))
ESPTOOL ?= esptool
PORT ?= /dev/ttyUSB0

.PHONY: all asm emit info flash clean

all: display.bin

display.bin: display.jbo
	$(JBOCC) --target $(TARGET) $< -o $@

asm: display.S

display.S: display.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: display.jbo
	$(JBOCC) --emit $<

info: display.bin
	$(ESPTOOL) --chip $(CHIP) image-info $<

flash: display.bin
	$(ESPTOOL) --chip $(CHIP) --port $(PORT) write-flash 0x0 $<

clean:
	rm -f display.S display.o display.elf display.bin
```
