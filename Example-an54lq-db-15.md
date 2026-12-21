> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# Raytac AN54LQ-DB-15 (`an54lq-db-15`)

nRF54L15 chip-antenna demo board P1.09 blink.

```sh
jbocc --emit examples/an54lq-db-15/an54lq-db-15.jbo
jbocc --target an54lq-db-15 -S examples/an54lq-db-15/an54lq-db-15.jbo -o an54lq-db-15.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`an54lq-db-15.jbo`)

```text
# Raytac AN54LQ-DB-15 — nRF54L15 chip-antenna demo board P1.09 blink
led = 9.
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
TARGET ?= an54lq-db-15

.PHONY: all asm emit clean

all: an54lq-db-15.S

asm: an54lq-db-15.S

an54lq-db-15.S: an54lq-db-15.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: an54lq-db-15.jbo
	$(JBOCC) --emit $<

clean:
	rm -f an54lq-db-15.S an54lq-db-15.o an54lq-db-15.elf an54lq-db-15.bin
```
