# Examples Index

Every example in `jbocc/examples/` has its own wiki page (**110** total).

## Language & Feature Examples

| Example | Description |
|---|---|
| [example](Example-example) | Basic assertions, `xu` yes/no questions and `ma` lookup queries |
| [natural](Example-natural) | Natural fragment: `.i` separators, `se`, tanru, `be ... be'o` and `na` negation |
| [print](Example-print) | Quoted printing (`--english` translation) and ESP32-C3 / C6 / S3 UART0 firmware |
| [logic](Example-logic) | Custom prefix Boolean `test` expressions (`na`, `je`, `ja`) |
| [scope](Example-scope) | Lexical fact scopes with `tu'e` and `tu'u` (native, cross and WebAssembly) |
| [math](Example-math) | Compile-time arithmetic, operators, short-circuit logic and scoped bindings |
| [functions](Example-functions) | Multi-word dotted `fancu ... gasnu ... fanmo fancu` definitions |
| [if](Example-if) | Compile-time conditionals with `ganai ... gi ... fanmo ganai` (`if`/`then`/`end if`) |
| [while](Example-while) | Compile-time while loops with `cabna ... gasnu ... fanmo cabna` (`while`/`do`/`end while`) |
| [for](Example-for) | Compile-time for loops with `ro ...; ...; ... gasnu ... fanmo ro` (`for`/`do`/`end for`) |
| [do-while](Example-do-while) | Compile-time do-while loops with `gasnu ... cabna <cond> fanmo gasnu` (`do`/`while`/`end do`) |
| [array](Example-array) | Homogeneous compile-time arrays with `cnino liste <name> [vasru n] <type>` |
| [list](Example-list) | Heterogeneous dynamic lists with `cnino porsi <name>` |
| [map](Example-map) | Heterogeneous maps (any-type keys & values) with `cnino mapti <name>` |
| [overloading](Example-overloading) | Fixed bit-sized types (`i8..u64`, `f32/f64`) and `pamei` operator overloading |
| [struct](Example-struct) | Named structs with dotted names (`stura .name ... fanmo stura`) and typed fields |
| [methods](Example-methods) | Type methods (`pe <type>`) and calls (`gasnu .m(...) fi <obj>`) with `sevzi` and `vasru` inheritance |
| [package](Example-package) | Package namespaces (`girzu`), global reset (`girzu .`), and imports (`pilno`) |
| [types](Example-types) | v0.6.0 arena-backed `.lerfu` string struct, resizing methods, and first-class structs |
| [english](Example-english) | Alternate input token language (`-il en` / `--input-language lang/en.json`) |
| [events](Example-events) | Native typed events (`fasnu`/`event`, `ca`/`when`, `mrilu`/`emit`, `cpacu`/`receives`, `denpa`/`deferred`) |
| [threads](Example-threads) | Unsafe native raw threads & alternating-bit bidirectional mailboxes (`kansa`/`thread`, `lanli`/`poll`, `tcidu`/`read`, `ciska`/`write`, `penmi`/`join`, `ganlo`/`close`) |

## Hardware & Peripheral Demos

| Example | Description |
|---|---|
| [blink](Example-blink) | Bare-metal ESP32 / C3 / C5 / C6 / S3 / RP2040 / XIAO MG24 / UNO R3 & R4 / Zynq-7010 LED blink loop |
| [cam](Example-cam) | Bare-metal ESP32-S3 OV2640 camera capture (configurable pins, LCD_CAM + GDMA + PGM UART0) |
| [cam-ov3660](Example-cam-ov3660) | ESP32-S3-N16R8 OV3660 camera (16-bit SCCB) + external antenna switch |
| [display](Example-display) | Standard ESP32-C6 / C5 / C3 SPI/I2C displays (SSD1306, ST7789, ILI9341) |
| [uno-r4-matrix](Example-uno-r4-matrix) | Arduino UNO R4 WiFi (RA4M1) 12×8 LED matrix demo |
| [sdr-ad9363](Example-sdr-ad9363) | 7010 AD9363 SDR board (XC7Z010CLG400 + AD9363ABCZ) RF init & SPI config |
| [heltec-lora-v4](Example-heltec-lora-v4) | Heltec ESP32 LoRa V4 (ESP32-S3 + SX1262 915 MHz + 0.96" OLED). |
| [wukong](Example-wukong) | ELECFREAKS micro:bit Wukong Expansion Board (8× servos, 2× DC motors) |
| [microsd](Example-microsd) | Adafruit MicroSD Card Breakout Board+ [ADA254] SPI wiring & CS/bus check |
| [t-radar](Example-t-radar) | LILYGO T-Radar V1.0 (Acconeer A121 PCR) SPI enable & CS check |
| [epm240](Example-epm240) | Altera / Intel MAX II EPM240T100C5 CPLD Verilog starter (50 MHz blink & logic) |

## Per-Target Examples (77)

| Target / Example | Description |
|---|---|
| [adf4351-rf](Example-adf4351-rf) | ADF4351 RF Signal Generator — STM32 + ADF4351 3-wire SPI LE/CLK/DAT pulse |
| [an54lq-db-15](Example-an54lq-db-15) | Raytac AN54LQ-DB-15 — nRF54L15 chip-antenna demo board P1.09 blink |
| [an54lq-uat](Example-an54lq-uat) | Raytac AN54LQ-UAT — nRF54L15 BLE 6.0 u.FL AT module P1.07 pulse |
| [android-arm64](Example-android-arm64) | Android ARM64 (arm64-v8a) — Android NDK arm64-v8a ELF host check |
| [android-armv7](Example-android-armv7) | Android ARMv7 (armeabi-v7a) — Android NDK armeabi-v7a ELF host check |
| [android-x64](Example-android-x64) | Android x86_64 — Android NDK x86_64 emulator/device check |
| [android-x86](Example-android-x86) | Android x86 (i686) — Android NDK 32-bit x86 cdecl ELF check |
| [artemis-atp](Example-artemis-atp) | SparkFun Artemis ATP — Apollo3 Cortex-M4F pin 47 LED pulse |
| [cuda-ptx](Example-cuda-ptx) | NVIDIA CUDA PTX — PTX 7.0 sm_50 kernel emitting global byte array via vprintf |
| [esp32](Example-esp32) | ESP32-WROOM-32 — ESP32-WROOM-32 GPIO 2 onboard LED blink |
| [esp32-2432s028r](Example-esp32-2432s028r) | ESP32-2432S028R (CYD) — Cheap Yellow Display 2.8" ILI9341 backlight GPIO 21 + RGB red GPIO 4 |
| [esp32-c3](Example-esp32-c3) | ESP32-C3 — ESP32-C3 RV32IMC GPIO 3 blink |
| [esp32-c5](Example-esp32-c5) | ESP32-C5 — ESP32-C5 dual-band 2.4/5 GHz Wi-Fi 6 GPIO 6 blink |
| [esp32-c6](Example-esp32-c6) | ESP32-C6 — ESP32-C6 ST7789 240x240 display demo |
| [esp32-c6-watch](Example-esp32-c6-watch) | ESP32-C6 2.06" AMOLED Watch — C6 410x502 AMOLED watch ST7789/display test rect |
| [esp32-d1-mini](Example-esp32-d1-mini) | Type-C D1 Mini ESP32 — D1 Mini ESP32 GPIO 2 fast pulse |
| [esp32-devkitc-32](Example-esp32-devkitc-32) | ESP32-DevKitC-32 — DevKitC-32 30-pin terminal shield GPIO 16/17 alternating |
| [esp32-p4](Example-esp32-p4) | ESP32-P4-WIFI6-DEV-KIT — ESP32-P4 400 MHz RV32IMACF high-pin GPIO 40 blink |
| [esp32-p4-nano](Example-esp32-p4-nano) | ESP32-P4-NANO — ESP32-P4-NANO 32MB PSRAM GPIO 26 status pulse |
| [esp32-s3](Example-esp32-s3) | ESP32-S3 — ESP32-S3 OV2640 camera capture (LCD_CAM + GDMA) |
| [esp32-s3-cam-ov3660](Example-esp32-s3-cam-ov3660) | Waveshare ESP32-S3-CAM-OV3660 — S3-CAM OV3660 16-bit SCCB capture demo |
| [esp32-s3-eth-poe](Example-esp32-s3-eth-poe) | ESP32-S3 Ethernet PoE — S3 PoE camera + RJ45 capture demo |
| [esp32-s3-n16r8](Example-esp32-s3-n16r8) | ESP32-S3-N16R8 — S3-N16R8 external antenna switch + OV3660 16-bit SCCB capture |
| [esp32-s3-n8r8](Example-esp32-s3-n8r8) | ESP32-S3-N8R8 — S3 DevKitC-1 N8R8 onboard RGB/LED GPIO 48 pulse |
| [esp32-st7789-19](Example-esp32-st7789-19) | ESP32 16MB + 1.9" ST7789 — ESP32 1.9-inch ST7789 170x320 backlight pulse on GPIO 32 |
| [esp8266](Example-esp8266) | Freenove ESP8266 — ESP8266 onboard LED (GPIO 2) blink @ 160 MHz |
| [esp8266-d1-mini](Example-esp8266-d1-mini) | D1 Mini ESP8266 Type-C — D1 Mini Type-C D4/D2 dual-pin toggle |
| [esp8266-nodemcu](Example-esp8266-nodemcu) | Hosyond ESP8266 NodeMCU ESP-12E — NodeMCU CP2102 ESP-12E D4 (GPIO 2) heartbeat |
| [freebsd-arm64](Example-freebsd-arm64) | FreeBSD ARM64 — FreeBSD ELF AArch64 hosted puts check |
| [freebsd-x64](Example-freebsd-x64) | FreeBSD x86-64 — FreeBSD ELF x86-64 hosted puts check |
| [klayers-p4-eth](Example-klayers-p4-eth) | KLAYERS ESP32-P4 Ethernet — KLAYERS P4 100 Mbps RJ45 status GPIO 32 blink |
| [klayers-s3-349](Example-klayers-s3-349) | KLAYERS S3 3.49" IPS — S3 172x640 IPS touchscreen display init(4) & clear |
| [linkstar-h68k-v2](Example-linkstar-h68k-v2) | LinkStar-H68K V2 — RK3568 4-core A55, 2.5GbE, 4GB RAM, 32GB eMMC check |
| [linux-arm64](Example-linux-arm64) | Linux ARM64 — AArch64 ELF host ABI check with 64-bit register math |
| [linux-ppc64le](Example-linux-ppc64le) | Linux PowerPC64 LE — PowerPC64 LE ELFv2 TOC-relative puts check |
| [linux-riscv](Example-linux-riscv) | Linux RISC-V 64 (RV64GC) — Static RV64GC LP64D syscall check |
| [linux-sparc64](Example-linux-sparc64) | Linux SPARC64 — SPARC V9 64-bit hosted puts check |
| [linux-x64](Example-linux-x64) | Linux x86-64 — Bare-metal static Linux x86-64 syscall check |
| [m5stack-nanoc6](Example-m5stack-nanoc6) | M5Stack NanoC6 — NanoC6 blue LED (GPIO 7) + IR TX (GPIO 3) demo |
| [m5sticks3](Example-m5sticks3) | M5Stack M5StickS3 — M5StickS3 mini IoT status LED GPIO 10 pulse |
| [macos-arm64](Example-macos-arm64) | macOS Apple Silicon ARM64 — Mach-O Apple Silicon ARM64 host check with page math |
| [macos-x64](Example-macos-x64) | macOS Intel x86-64 — Mach-O Intel x86-64 host check with Mach-O symbol math |
| [microbit-wukong](Example-microbit-wukong) | micro:bit Wukong — Wukong servo S0 sweep + motor M1 drive |
| [nano-esp32](Example-nano-esp32) | Arduino Nano ESP32 — Nano ESP32 [ABX00083] onboard LED GPIO 48 blink |
| [netbsd-arm64](Example-netbsd-arm64) | NetBSD ARM64 — NetBSD ELF AArch64 hosted puts check |
| [netbsd-x64](Example-netbsd-x64) | NetBSD x86-64 — NetBSD ELF x86-64 hosted puts check |
| [nrf54l15-dk](Example-nrf54l15-dk) | Nordic nRF54L15-DK — nRF54L15 Cortex-M33 @ 128 MHz P1.10 LED blink |
| [nucleo-l010rb](Example-nucleo-l010rb) | ST NUCLEO-L010RB — STM32L010RB Nucleo-64 LD2 (PA5) blink |
| [openbsd-arm64](Example-openbsd-arm64) | OpenBSD ARM64 — OpenBSD ELF AArch64 hosted puts check |
| [openbsd-x64](Example-openbsd-x64) | OpenBSD x86-64 — OpenBSD ELF x86-64 hosted puts check |
| [rak4631](Example-rak4631) | RAKwireless RAK4631 — nRF52840 + SX1262 915 MHz LoRa init & TX |
| [recomputer-j4012](Example-recomputer-j4012) | reComputer J4012 Classic — Jetson Orin NX 16GB, 100 TOPS JetPack 5.x check |
| [recomputer-j4012-super](Example-recomputer-j4012-super) | reComputer J4012 Super — Jetson Orin NX 16GB, 157 TOPS MAXN 40W check |
| [rp2040](Example-rp2040) | RP2040 / Raspberry Pi Pico — Pico onboard LED (GPIO 25) blink |
| [rp2350-geek](Example-rp2350-geek) | Waveshare RP2350 GEEK — RP2350 GEEK 1.14" LCD backlight GPIO 25 pulse |
| [rp2350-matrix](Example-rp2350-matrix) | RP2350 Matrix — RP2350 8x8 RGB Matrix Dout pin (GPIO 25) pulse |
| [rp2350b-plus-w](Example-rp2350b-plus-w) | Waveshare RP2350B-Plus-W — RP2350B-Plus-W Wi-Fi/BT GPIO 25 blink |
| [rpi-arm64](Example-rpi-arm64) | Raspberry Pi ARM64 — Pi 3 / 4 / 5 / CM4 / CM5 AArch64 + CAN-Bus(FD) HAT check |
| [rpi-armv6](Example-rpi-armv6) | Raspberry Pi ARMv6 — Pi 1 / Zero / Zero W ARMv6 32-bit Linux check |
| [rpi-armv7](Example-rpi-armv7) | Raspberry Pi ARMv7 — Pi 2 / 3 / 4 / Zero 2 W ARMv7 32-bit Linux check |
| [sensecap-m4-square](Example-sensecap-m4-square) | SenseCAP M4 Square — LoRaWAN x86-64 edge gateway EU/US channel math |
| [sensecap-multi](Example-sensecap-multi) | SenseCAP Multi — ARM64 PoE multi-server LoRaWAN gateway check |
| [teensy2pp](Example-teensy2pp) | Teensy 2.0++ — AT90USB1286 onboard D6 LED blink |
| [teensy41](Example-teensy41) | Teensy 4.1 — i.MX RT1062 @ 600 MHz pin 13 onboard LED blink |
| [thinknode-m2](Example-thinknode-m2) | ThinkNode M2 LoRa — ThinkNode M2 SX1262 915 MHz LoRa init + I2C OLED |
| [uno-q-mcu](Example-uno-q-mcu) | Arduino UNO Q MCU — STM32U585 PA5 status LED blink |
| [uno-q-mpu](Example-uno-q-mpu) | Arduino UNO Q MPU — Qualcomm QRB2210 Debian ARM64 MPU + Modulino Qwiic note |
| [uno-r3](Example-uno-r3) | Arduino UNO R3 — ATmega328P onboard D13 LED blink |
| [uno-r4-wifi](Example-uno-r4-wifi) | Arduino UNO R4 WiFi — RA4M1 12x8 LED matrix corner frame |
| [waveshare-s3-epaper](Example-waveshare-s3-epaper) | Waveshare S3 1.69" E6 e-Paper — S3 Spectra 6 full-color e-paper init(3) & clear |
| [waveshare-s3-watch](Example-waveshare-s3-watch) | Waveshare S3 2.06" Watch — S3R8 32MB Flash watch GPIO 21 haptic/LED pulse |
| [windows-arm64](Example-windows-arm64) | Windows ARM64 — Win64 ARM64 PE/COFF host check |
| [windows-x64](Example-windows-x64) | Windows x64 — Win64 PE/COFF shadow-space ABI check |
| [xiao-mg24](Example-xiao-mg24) | Seeed XIAO MG24 — EFR32MG24 Cortex-M33 LED pin 0 blink |
| [xiao-samd21](Example-xiao-samd21) | Seeed XIAO SAMD21 — ATSAMD21G18A Cortex-M0+ pin 10 blink |
| [xteink-x3](Example-xteink-x3) | XTEINK X3 eBook Reader — XTEINK X3 ESP32-C3 SPI e-paper clear demo |
| [zynq-7010](Example-zynq-7010) | 7010 AD9363 SDR Board — XC7Z010 + AD9363ABCZ RF init @ 2400 MHz + SPI reg write |
