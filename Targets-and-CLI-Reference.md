# Targets and CLI Reference

## Command-Line Usage

```text
jbocc [options] (FILE | - | --eval STR)
```

Supply exactly one input (`FILE`, `-` for stdin, or `--eval STR`). With no input, `jbocc` writes `Error: no input files` to stderr and exits with status `2`.

| Option | Behavior |
|---|---|
| `--eval "STR"` | Compile a quoted source string (supports multiple lines). |
| `-t NAME`, `--target NAME` | Select a build target (defaults to the compiler host). |
| `--list-targets` | List all **78** supported assembly targets and exit. |
| `-S`, `--asm` | Write assembly (`.S`) and stop before assembling. Use `-S -o -` for stdout. |
| `-c`, `--compile` | Assemble to a relocatable object (`.o` / `.obj`) without linking. |
| `-o FILE`, `--output FILE` | Set output filename (executable, object, or assembly). |
| `--wasm FILE` | Write a portable WebAssembly module to `FILE`. |
| `--run` | Evaluate the program directly and print results. |
| `--emit` | Print the lowered instruction listing (rejects `test` directives). |
| `-e`, `--english` | Translate supported quoted print statements into English. |
| `-il LANG`, `--input-language LANG` | Select input token language: `jbo` (default), `en` (built-in), or a path to a `.json` token file. |
| `--bind-c header.h [impl.c ...] -o prefix` | Parse a C header (via `libclang` when installed, or built-in prototype parser) into `prefix.jbo` wrapper and `prefix.a` static archive. |
| `-h`, `--help` | Show usage. |

At most one mode (`-c`, `-S`, `--run`, `--emit`, `--wasm`) may be chosen. `--target` and `-o` apply to native/embedded compilation only.

## Toolchain Environment Variables

| Variable | Overrides |
|---|---|
| `JBOCC_CC` | Host native compiler/linker executable (`cc` on Linux, `clang` on macOS/Windows) |
| `JBOCC_CLANG` | Cross-compiler Clang executable |
| `JBOCC_XTENSA_CC` | `xtensa-esp32s3-elf-gcc` for ESP32-S3 |
| `JBOCC_XTENSA_ESP32_CC` | `xtensa-esp32-elf-gcc` for ESP32 (LX6) |
| `JBOCC_XTENSA_LX106_CC` | `xtensa-lx106-elf-gcc` for ESP8266 |
| `JBOCC_ARM_CC` | `arm-none-eabi-gcc` for ARM Cortex-M targets |
| `JBOCC_AVR_CC` | `avr-gcc` for `uno-r3` / `teensy2pp` |
| `JBOCC_ESPTOOL` | Espressif `esptool` executable for ESP firmware `.bin` images |
| `JBOCC_C3_QEMU`, `JBOCC_C6_QEMU`, `JBOCC_S3_QEMU` | Optional QEMU boot checks in CTest |

## WebAssembly

```sh
jbocc --wasm scope.wasm examples/scope/scope.jbo
node examples/run.mjs scope.wasm
```

Modules export `memory` and `run()` and import `env.write(i32 pointer, i32 byteCount)` for UTF-8 output.

## All 78 Build Targets

Source of truth: `src/targets.c`. Every target has a dedicated example wiki page linked below.

| Target | Triple | Example |
|---|---|---|
| `linux-arm64` | `aarch64-linux-gnu` | [Example-linux-arm64](Example-linux-arm64) |
| `macos-x64` | `x86_64-apple-darwin` | [Example-macos-x64](Example-macos-x64) |
| `macos-arm64` | `arm64-apple-darwin` | [Example-macos-arm64](Example-macos-arm64) |
| `windows-x64` | `x86_64-pc-windows-msvc` | [Example-windows-x64](Example-windows-x64) |
| `windows-arm64` | `aarch64-pc-windows-msvc` | [Example-windows-arm64](Example-windows-arm64) |
| `linux-x64` | `x86_64-linux-gnu` | [Example-linux-x64](Example-linux-x64) |
| `linux-riscv` | `riscv64-linux-gnu` | [Example-linux-riscv](Example-linux-riscv) |
| `freebsd-x64` | `x86_64-unknown-freebsd` | [Example-freebsd-x64](Example-freebsd-x64) |
| `freebsd-arm64` | `aarch64-unknown-freebsd` | [Example-freebsd-arm64](Example-freebsd-arm64) |
| `openbsd-x64` | `x86_64-unknown-openbsd` | [Example-openbsd-x64](Example-openbsd-x64) |
| `openbsd-arm64` | `aarch64-unknown-openbsd` | [Example-openbsd-arm64](Example-openbsd-arm64) |
| `netbsd-x64` | `x86_64-unknown-netbsd` | [Example-netbsd-x64](Example-netbsd-x64) |
| `netbsd-arm64` | `aarch64-unknown-netbsd` | [Example-netbsd-arm64](Example-netbsd-arm64) |
| `linux-ppc64le` | `powerpc64le-linux-gnu` | [Example-linux-ppc64le](Example-linux-ppc64le) |
| `linux-sparc64` | `sparc64-linux-gnu` | [Example-linux-sparc64](Example-linux-sparc64) |
| `cuda-ptx` | `nvptx64-nvidia-cuda` | [Example-cuda-ptx](Example-cuda-ptx) |
| `android-arm64` | `aarch64-linux-android` | [Example-android-arm64](Example-android-arm64) |
| `android-armv7` | `armv7a-linux-androideabi` | [Example-android-armv7](Example-android-armv7) |
| `android-x64` | `x86_64-linux-android` | [Example-android-x64](Example-android-x64) |
| `android-x86` | `i686-linux-android` | [Example-android-x86](Example-android-x86) |
| `sensecap-m4-square` | `x86_64-linux-gnu` | [Example-sensecap-m4-square](Example-sensecap-m4-square) |
| `sensecap-multi` | `aarch64-linux-gnu` | [Example-sensecap-multi](Example-sensecap-multi) |
| `linkstar-h68k-v2` | `aarch64-linux-gnu` | [Example-linkstar-h68k-v2](Example-linkstar-h68k-v2) |
| `recomputer-j4012` | `aarch64-linux-gnu` | [Example-recomputer-j4012](Example-recomputer-j4012) |
| `recomputer-j4012-super` | `aarch64-linux-gnu` | [Example-recomputer-j4012-super](Example-recomputer-j4012-super) |
| `rpi-armv6` | `arm-linux-gnueabi` | [Example-rpi-armv6](Example-rpi-armv6) |
| `rpi-armv7` | `arm-linux-gnueabihf` | [Example-rpi-armv7](Example-rpi-armv7) |
| `rpi-arm64` | `aarch64-linux-gnu` | [Example-rpi-arm64](Example-rpi-arm64) |
| `esp8266` | `xtensa-lx106-elf` | [Example-esp8266](Example-esp8266) |
| `esp8266-nodemcu` | `xtensa-lx106-elf` | [Example-esp8266-nodemcu](Example-esp8266-nodemcu) |
| `esp8266-d1-mini` | `xtensa-lx106-elf` | [Example-esp8266-d1-mini](Example-esp8266-d1-mini) |
| `esp32` | `xtensa-esp32-elf` | [Example-esp32](Example-esp32) |
| `esp32-devkitc-32` | `xtensa-esp32-elf` | [Example-esp32-devkitc-32](Example-esp32-devkitc-32) |
| `esp32-d1-mini` | `xtensa-esp32-elf` | [Example-esp32-d1-mini](Example-esp32-d1-mini) |
| `esp32-st7789-19` | `xtensa-esp32-elf` | [Example-esp32-st7789-19](Example-esp32-st7789-19) |
| `esp32-2432s028r` | `xtensa-esp32-elf` | [Example-esp32-2432s028r](Example-esp32-2432s028r) |
| `esp32-c3` | `riscv32-unknown-elf` | [Example-esp32-c3](Example-esp32-c3) |
| `xteink-x3` | `riscv32-unknown-elf` | [Example-xteink-x3](Example-xteink-x3) |
| `esp32-c5` | `riscv32-unknown-elf` | [Example-esp32-c5](Example-esp32-c5) |
| `esp32-c6` | `riscv32-unknown-elf` | [Example-esp32-c6](Example-esp32-c6) |
| `m5stack-nanoc6` | `riscv32-unknown-elf` | [Example-m5stack-nanoc6](Example-m5stack-nanoc6) |
| `esp32-c6-watch` | `riscv32-unknown-elf` | [Example-esp32-c6-watch](Example-esp32-c6-watch) |
| `esp32-p4` | `riscv32-unknown-elf` | [Example-esp32-p4](Example-esp32-p4) |
| `esp32-p4-nano` | `riscv32-unknown-elf` | [Example-esp32-p4-nano](Example-esp32-p4-nano) |
| `klayers-p4-eth` | `riscv32-unknown-elf` | [Example-klayers-p4-eth](Example-klayers-p4-eth) |
| `esp32-s3` | `xtensa-esp32s3-elf` | [Example-esp32-s3](Example-esp32-s3) |
| `esp32-s3-n8r8` | `xtensa-esp32s3-elf` | [Example-esp32-s3-n8r8](Example-esp32-s3-n8r8) |
| `esp32-s3-n16r8` | `xtensa-esp32s3-elf` | [Example-esp32-s3-n16r8](Example-esp32-s3-n16r8) |
| `heltec-lora-v4` | `xtensa-esp32s3-elf` | [Example-heltec-lora-v4](Example-heltec-lora-v4) |
| `thinknode-m2` | `xtensa-esp32s3-elf` | [Example-thinknode-m2](Example-thinknode-m2) |
| `waveshare-s3-watch` | `xtensa-esp32s3-elf` | [Example-waveshare-s3-watch](Example-waveshare-s3-watch) |
| `waveshare-s3-epaper` | `xtensa-esp32s3-elf` | [Example-waveshare-s3-epaper](Example-waveshare-s3-epaper) |
| `klayers-s3-349` | `xtensa-esp32s3-elf` | [Example-klayers-s3-349](Example-klayers-s3-349) |
| `nano-esp32` | `xtensa-esp32s3-elf` | [Example-nano-esp32](Example-nano-esp32) |
| `esp32-s3-eth-poe` | `xtensa-esp32s3-elf` | [Example-esp32-s3-eth-poe](Example-esp32-s3-eth-poe) |
| `esp32-s3-cam-ov3660` | `xtensa-esp32s3-elf` | [Example-esp32-s3-cam-ov3660](Example-esp32-s3-cam-ov3660) |
| `m5sticks3` | `xtensa-esp32s3-elf` | [Example-m5sticks3](Example-m5sticks3) |
| `rp2040` | `arm-none-eabi` | [Example-rp2040](Example-rp2040) |
| `rp2350-geek` | `arm-none-eabi` | [Example-rp2350-geek](Example-rp2350-geek) |
| `rp2350b-plus-w` | `arm-none-eabi` | [Example-rp2350b-plus-w](Example-rp2350b-plus-w) |
| `rp2350-matrix` | `arm-none-eabi` | [Example-rp2350-matrix](Example-rp2350-matrix) |
| `xiao-mg24` | `arm-none-eabi` | [Example-xiao-mg24](Example-xiao-mg24) |
| `xiao-samd21` | `arm-none-eabi` | [Example-xiao-samd21](Example-xiao-samd21) |
| `uno-r3` | `avr` | [Example-uno-r3](Example-uno-r3) |
| `uno-r4-wifi` | `arm-none-eabi` | [Example-uno-r4-wifi](Example-uno-r4-wifi) |
| `uno-q-mpu` | `aarch64-linux-gnu` | [Example-uno-q-mpu](Example-uno-q-mpu) |
| `uno-q-mcu` | `arm-none-eabi` | [Example-uno-q-mcu](Example-uno-q-mcu) |
| `microbit-wukong` | `arm-none-eabi` | [Example-microbit-wukong](Example-microbit-wukong) |
| `rak4631` | `arm-none-eabi` | [Example-rak4631](Example-rak4631) |
| `nrf54l15-dk` | `arm-none-eabi` | [Example-nrf54l15-dk](Example-nrf54l15-dk) |
| `an54lq-db-15` | `arm-none-eabi` | [Example-an54lq-db-15](Example-an54lq-db-15) |
| `an54lq-uat` | `arm-none-eabi` | [Example-an54lq-uat](Example-an54lq-uat) |
| `teensy2pp` | `avr` | [Example-teensy2pp](Example-teensy2pp) |
| `teensy41` | `arm-none-eabi` | [Example-teensy41](Example-teensy41) |
| `artemis-atp` | `arm-none-eabi` | [Example-artemis-atp](Example-artemis-atp) |
| `adf4351-rf` | `arm-none-eabi` | [Example-adf4351-rf](Example-adf4351-rf) |
| `nucleo-l010rb` | `arm-none-eabi` | [Example-nucleo-l010rb](Example-nucleo-l010rb) |
| `zynq-7010` | `arm-none-eabi` | [Example-zynq-7010](Example-zynq-7010) |
