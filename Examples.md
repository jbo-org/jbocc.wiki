# Examples Index

Every example in `jbocc/examples/` has its own wiki page (**33** total: 22 language/feature examples + 11 distinct hardware/peripheral demos).

Duplicate per-board blink clones and 3-line target stubs were pruned so every remaining example teaches a distinct language feature or hardware subsystem and passes verification.

## Language & Feature Examples (22)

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

## Hardware & Peripheral Demos (11)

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
