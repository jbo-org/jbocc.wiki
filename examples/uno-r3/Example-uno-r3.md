> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# Arduino UNO R3 (`uno-r3`)

ATmega328P onboard D13 LED blink.

```sh
jbocc --emit examples/uno-r3/uno-r3.jbo
jbocc --target uno-r3 -S examples/uno-r3/uno-r3.jbo -o uno-r3.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`uno-r3.jbo`)

```jbo
# Arduino UNO R3 — ATmega328P onboard D13 LED blink
d13 = 13.
minde .gpio .output be d13 fanmo minde.
rapli.
minde .gpio .high be d13 fanmo minde.
minde .delay be 500 fanmo minde.
minde .gpio .low be d13 fanmo minde.
minde .delay be 500 fanmo minde.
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
