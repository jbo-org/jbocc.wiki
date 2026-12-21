> [Examples Index](Examples) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# Heltec ESP32 LoRa V4 (ESP32-S3 + SX1262 + OLED)

[heltec-lora-v4.jbo](#source-helteclorav4jbo) targets the **Heltec WiFi LoRa 32 V4** (`--target heltec-lora-v4`, ESP32-S3 Xtensa LX7, 16 MB Flash, 2 MB PSRAM, SX1262 915 MHz LoRa radio, 0.96" SSD1306/SSD1315 I2C OLED, GPS & solar power connectors).

## Onboard pinout

| Function | GPIO |
|---|---:|
| LoRa SX1262 SCLK / MOSI / MISO | 9 / 10 / 11 |
| LoRa SX1262 CS (NSS) / RST / BUSY / DIO1 | 8 / 12 / 13 / 14 |
| RF switch / FEM enable (`CSD`) | 2 |
| OLED I2C SDA / SCL | 17 / 18 (override in `.jbo` if your board differs) |

## Build

Requires `xtensa-esp32s3-elf-gcc` (`JBOCC_XTENSA_CC`) and `esptool` v5 (`JBOCC_ESPTOOL`) for `.bin` images; assembly emission and `--emit` work with `jbocc` alone.

```sh
make emit
make asm
make              # builds heltec-lora-v4.bin with --flash-size 16MB
make flash PORT=/dev/ttyUSB0
make clean
```

See the [hardware reference](Language-Specification).

## Source (`heltec-lora-v4.jbo`)

```jbo
# Heltec ESP32 LoRa V4 (ESP32-S3 + SX1262 915 MHz + 0.96" OLED).
# Enables external RF antenna switch (GPIO 2), initializes SX1262 LoRa
# at 915 MHz, initializes the onboard SSD1306/SSD1315 I2C OLED, and
# sends an SX1262 command.

minde .antenna .mode be 2, 1 fanmo minde.

minde .lora .spi be 9, 10, 11, 8, 12, 13, 14 fanmo minde.
minde .lora .init be 915 fanmo minde.
minde .lora .tx be 131, 0 fanmo minde.

minde .display .i2c be 17, 18 fanmo minde.
minde .display .init be 0 fanmo minde.
minde .display .clear be 0 fanmo minde.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
ESPTOOL ?= esptool
PORT ?= /dev/ttyUSB0

.PHONY: all asm emit info flash clean

all: heltec-lora-v4.bin

heltec-lora-v4.bin: heltec-lora-v4.jbo
	$(JBOCC) --target heltec-lora-v4 $< -o $@

asm: heltec-lora-v4.S

heltec-lora-v4.S: heltec-lora-v4.jbo
	$(JBOCC) --target heltec-lora-v4 -S $< -o $@

emit: heltec-lora-v4.jbo
	$(JBOCC) --emit $<

info: heltec-lora-v4.bin
	$(ESPTOOL) --chip esp32s3 image-info $<

flash: heltec-lora-v4.bin
	$(ESPTOOL) --chip esp32s3 --port $(PORT) write-flash 0x0 $<

clean:
	rm -f heltec-lora-v4.S heltec-lora-v4.o heltec-lora-v4.elf heltec-lora-v4.bin
```
