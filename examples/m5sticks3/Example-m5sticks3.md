> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# M5Stack M5StickS3 (`m5sticks3`)

M5StickS3 mini IoT status LED GPIO 10 pulse.

```sh
jbocc --emit examples/m5sticks3/m5sticks3.jbo
jbocc --target m5sticks3 -S examples/m5sticks3/m5sticks3.jbo -o m5sticks3.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`m5sticks3.jbo`)

```jbo
# M5Stack M5StickS3 — M5StickS3 mini IoT status LED GPIO 10 pulse
led = 10.
minde .gpio .output be led fanmo minde.
rapli.
minde .gpio .high be led fanmo minde.
minde .delay be 200 fanmo minde.
minde .gpio .low be led fanmo minde.
minde .delay be 200 fanmo minde.
fanmo rapli.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
TARGET ?= m5sticks3

.PHONY: all asm emit clean

all: m5sticks3.S

asm: m5sticks3.S

m5sticks3.S: m5sticks3.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: m5sticks3.jbo
	$(JBOCC) --emit $<

clean:
	rm -f m5sticks3.S m5sticks3.o m5sticks3.elf m5sticks3.bin
```
