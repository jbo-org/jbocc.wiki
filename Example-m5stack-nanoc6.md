> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# M5Stack NanoC6 (`m5stack-nanoc6`)

NanoC6 blue LED (GPIO 7) + IR TX (GPIO 3) demo.

```sh
jbocc --emit examples/m5stack-nanoc6/m5stack-nanoc6.jbo
jbocc --target m5stack-nanoc6 -S examples/m5stack-nanoc6/m5stack-nanoc6.jbo -o m5stack-nanoc6.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`m5stack-nanoc6.jbo`)

```text
# M5Stack NanoC6 — NanoC6 blue LED (GPIO 7) + IR TX (GPIO 3) demo
blue = 7.
ir = 3.
.gpio .output(blue).
.gpio .output(ir).
rapli.
.gpio .high(blue).
.delay(250).
.gpio .low(blue).
.delay(250).
fanmo rapli.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
TARGET ?= m5stack-nanoc6

.PHONY: all asm emit clean

all: m5stack-nanoc6.S

asm: m5stack-nanoc6.S

m5stack-nanoc6.S: m5stack-nanoc6.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: m5stack-nanoc6.jbo
	$(JBOCC) --emit $<

clean:
	rm -f m5stack-nanoc6.S m5stack-nanoc6.o m5stack-nanoc6.elf m5stack-nanoc6.bin
```
