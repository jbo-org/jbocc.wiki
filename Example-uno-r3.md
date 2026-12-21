> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# Arduino UNO R3 (`uno-r3`)

ATmega328P onboard D13 LED blink.

```sh
jbocc --emit examples/uno-r3/uno-r3.jbo
jbocc --target uno-r3 -S examples/uno-r3/uno-r3.jbo -o uno-r3.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`uno-r3.jbo`)

```text
# Arduino UNO R3 — ATmega328P onboard D13 LED blink
d13 = 13.
.gpio .output(d13).
rapli.
.gpio .high(d13).
.delay(500).
.gpio .low(d13).
.delay(500).
fanmo rapli.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
TARGET ?= uno-r3

.PHONY: all asm emit clean

all: uno-r3.S

asm: uno-r3.S

uno-r3.S: uno-r3.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: uno-r3.jbo
	$(JBOCC) --emit $<

clean:
	rm -f uno-r3.S uno-r3.o uno-r3.elf uno-r3.bin
```
