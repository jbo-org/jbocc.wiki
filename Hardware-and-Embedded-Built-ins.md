# Hardware and Embedded Built-ins

`jbocc` provides compile-time-folded hardware built-ins that emit bare-metal runtime operations for microcontroller targets. Use `--emit` to inspect the lowered operation listing without a target device. Direct execution (`--run`), desktop binaries, and WebAssembly reject these operations.

See [Example-blink](Example-blink), [Example-display](Example-display), [Example-cam](Example-cam), [Example-cam-ov3660](Example-cam-ov3660), [Example-uno-r4-matrix](Example-uno-r4-matrix), [Example-sdr-ad9363](Example-sdr-ad9363), [Example-heltec-lora-v4](Example-heltec-lora-v4), and [Example-wukong](Example-wukong).

## GPIO, Delay & Infinite Loop

| Statement | Behavior |
|---|---|
| `.gpio .output(pin).` | Configure push-pull output, initially low. |
| `.gpio .high(pin).` | Drive configured pin high. |
| `.gpio .low(pin).` | Clear configured pin low. |
| `.delay(ms).` | Busy-wait integer milliseconds (`0` to `60,000`). Not a precise scheduling guarantee. |
| `rapli. ... fanmo rapli.` | Repeat the enclosed operations forever (top level only; no nesting; no code after `fanmo rapli`). |
| `.antenna .mode(pin, ext).` | Drive RF antenna switch GPIO (`0` = internal, `1` = external). |

## Displays (`.display.*`)

Available on ESP32-C6 / C5 / C3 / P4 and display-equipped S3 variants (`heltec-lora-v4`, `thinknode-m2`, `waveshare-s3-epaper`, `klayers-s3-349`):

| Statement | Behavior |
|---|---|
| `.display .spi(sclk, mosi, cs, dc, rst).` | Configure SPI display pins. |
| `.display .i2c(sda, scl).` | Configure I2C OLED pins. |
| `.display .init(type).` | Initialize display: `0` = SSD1306 128×64, `1` = ST7789 240×240, `2` = ILI9341 240×320, `3` = SPI e-paper (E6 / XTEINK), `4` = 172×640 IPS (`klayers-s3-349`). |
| `.display .clear(color).` | Clear display to 1-bit or RGB565 color. |
| `.display .pixel(x, y, color).` | Set a single pixel. |
| `.display .rect(x, y, w, h, color).` | Fill a rectangle. |

## Camera (`.cam.*`, ESP32-S3*)

| Statement | Behavior |
|---|---|
| `.cam .sensor(model).` | Select sensor: `2640` (OV2640 default, 8-bit regs) or `3660` (OV3660, 16-bit regs). |
| `.cam .sccb(siod, sioc).` | Configure open-drain SCCB/I2C SDA and SCL pins. |
| `.cam .sync(xclk, pclk, vsync, href).` | Configure DVP XCLK, PCLK, VSYNC, and HREF pins. |
| `.cam .data(d0, d1, d2, d3, d4, d5, d6, d7).` | Configure 8-bit parallel DVP data pins (Y2..Y9). |
| `.cam .init(xclk_mhz).` | Enable `LCD_CAM` + `GDMA`, drive XCLK (`1..20` MHz), route DVP pins, and configure QQVGA (`160x120`) YUV422. |
| `.cam .reg(addr, reg, val).` | Write an 8-bit SCCB register (`addr` `0..127`, `reg` `0..65535`, `val` `0..255`). |
| `.cam .capture().` | Capture one QQVGA frame into internal SRAM (`0x3fca0000`) and stream binary `P5` PGM luminance over UART0. |

All 14 camera pins must be distinct.

## Target-Specific Peripherals

| Target(s) | Statements |
|---|---|
| `uno-r4-wifi` | `.matrix .clear().`, `.matrix .set(row, col, on).`, `.matrix .show().` (12×8 LED matrix) |
| `zynq-7010` | `.rf .init(freq_mhz).`, `.rf .reg(reg, val).` (AD9363 via PS7 SPI0) |
| `heltec-lora-v4`, `thinknode-m2`, `rak4631` | `.lora .spi(sclk, mosi, miso, cs, rst, busy, dio1).`, `.lora .init(freq_mhz).`, `.lora .tx(op, byte).` (SX1262 LoRa) |
| `microbit-wukong` | `.servo .set(ch, angle).`, `.motor .set(ch, speed).` (8× servos, 2× DC motors) |

## Valid Pin Ranges by Board Family

| Target Family | Supported Pins |
|---|---|
| `esp8266`, `esp8266-nodemcu`, `esp8266-d1-mini` | GPIO `0, 2, 4, 5, 12..16` |
| `esp32`, `esp32-devkitc-32`, `esp32-d1-mini`, `esp32-st7789-19`, `esp32-2432s028r` | GPIO `2, 4, 5, 12..19, 21..23, 25..27, 32, 33` |
| `esp32-c3`, `xteink-x3` | GPIO `0, 1, 3, 4, 5, 6, 7, 10` |
| `esp32-c5` | GPIO `0..3, 6..10, 14..17, 22..26` |
| `esp32-c6`, `m5stack-nanoc6`, `esp32-c6-watch` | GPIO `0, 1, 2, 3, 6, 7, 10, 11, 14, 18..23` |
| `esp32-p4`, `esp32-p4-nano`, `klayers-p4-eth` | GPIO `0..54` |
| `esp32-s3*` (incl. N8R8, N16R8, Watch, ePaper, IPS, Nano, PoE, CAM, M5StickS3, Heltec, ThinkNode) | GPIO `1..18, 21, 38..42, 47, 48` |
| `rp2040`, `rp2350-geek`, `rp2350b-plus-w`, `rp2350-matrix` | GPIO `0..29` |
| `xiao-mg24` | GPIO `0..19` |
| `xiao-samd21` | Pins `0..10` |
| `uno-r3`, `teensy2pp` | Pins `0..19` |
| `uno-r4-wifi` | Pins `0..19` |
| `uno-q-mcu`, `nucleo-l010rb`, `adf4351-rf` | `PA0..PA15` (`0..15`) |
| `microbit-wukong`, `nrf54l15-dk`, `an54lq-db-15`, `an54lq-uat` | `0..31` |
| `rak4631`, `artemis-atp` | `0..47` |
| `teensy41` | Pins `0..41` |
| `zynq-7010` | MIO `0..53` |

Always check board-specific pin connections (such as JTAG, strapping, flash, PSRAM, USB, and UART0) before wiring hardware.
