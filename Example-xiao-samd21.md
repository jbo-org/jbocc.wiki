> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# Seeed XIAO SAMD21 (`xiao-samd21`)

ATSAMD21G18A Cortex-M0+ pin 10 blink.

```sh
jbocc --emit examples/xiao-samd21/xiao-samd21.jbo
jbocc --target xiao-samd21 -S examples/xiao-samd21/xiao-samd21.jbo -o xiao-samd21.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`xiao-samd21.jbo`)

```text
# Seeed XIAO SAMD21 — ATSAMD21G18A Cortex-M0+ pin 10 blink
led = 10.
.gpio .output(led).
rapli.
.gpio .high(led).
.delay(300).
.gpio .low(led).
.delay(300).
fanmo rapli.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
TARGET ?= xiao-samd21

.PHONY: all asm emit clean

all: xiao-samd21.S

asm: xiao-samd21.S

xiao-samd21.S: xiao-samd21.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: xiao-samd21.jbo
	$(JBOCC) --emit $<

clean:
	rm -f xiao-samd21.S xiao-samd21.o xiao-samd21.elf xiao-samd21.bin
```
