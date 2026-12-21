> [Examples Index](Examples) · [Basic Syntax and Natural Fragment](Basic-Syntax-and-Natural-Fragment) · [Targets and CLI Reference](Targets-and-CLI-Reference)

# Print

## Source (`print.jbo`)

```jbo
mi cusku lu mi citka ti li'u
```

## Run

```sh
jbocc --run examples/print/print.jbo
# mi citka ti

jbocc --run -e examples/print/print.jbo
# I eat this.
```

Compile to a native executable or WebAssembly:

```sh
jbocc -e examples/print/print.jbo -o print-demo && ./print-demo
jbocc --wasm print.wasm -e examples/print/print.jbo && node examples/run.mjs print.wasm
```

## ESP32-C3 / C6 / S3

```sh
jbocc --target esp32-c3 examples/print/print.jbo -o print.bin
jbocc --target esp32-c6 examples/print/print.jbo -o print-c6.bin
jbocc --target esp32-s3 examples/print/print.jbo -o print-s3.bin
```

Flash at offset `0x0` (replaces the bootloader — back up first) and open UART0 at `115200` baud, 8N1.

<details>
<summary>Makefile</summary>

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
NODE ?= node
TARGET ?= esp32-c3
CHIP := $(subst -,,$(TARGET))
ESPTOOL ?= esptool
PORT ?= /dev/ttyUSB0

.PHONY: all run run-english asm wasm run-wasm esp32-c3 esp32-c6 esp32-s3 flash clean

all: print

print: print.jbo
	$(JBOCC) $< -o $@

print-english: print.jbo
	$(JBOCC) -e $< -o $@

run: print.jbo
	$(JBOCC) --run $<

run-english: print.jbo
	$(JBOCC) --run -e $<

asm: print.S

print.S: print.jbo
	$(JBOCC) -S $< -o $@

wasm: print.wasm

print.wasm: print.jbo
	$(JBOCC) --wasm $@ $<

run-wasm: print.wasm
	$(NODE) ../run.mjs $<

esp32-c3: print.bin

print.bin: print.jbo
	$(JBOCC) --target esp32-c3 $< -o $@

esp32-c6: print-c6.bin

print-c6.bin: print.jbo
	$(JBOCC) --target esp32-c6 $< -o $@

esp32-s3: print-s3.bin

print-s3.bin: print.jbo
	$(JBOCC) --target esp32-s3 $< -o $@

flash: $(if $(filter esp32-s3,$(TARGET)),print-s3.bin,$(if $(filter esp32-c6,$(TARGET)),print-c6.bin,print.bin))
	$(ESPTOOL) --chip $(CHIP) --port $(PORT) write-flash 0x0 $<

clean:
	rm -f print print-english print.S print.o print.wasm print.elf print.bin print-c6.bin print-s3.bin
```

</details>
