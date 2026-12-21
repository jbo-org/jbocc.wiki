> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# Arduino UNO R4 WiFi (`uno-r4-wifi`)

RA4M1 12x8 LED matrix corner frame.

```sh
jbocc --emit examples/uno-r4-wifi/uno-r4-wifi.jbo
jbocc --target uno-r4-wifi -S examples/uno-r4-wifi/uno-r4-wifi.jbo -o uno-r4-wifi.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`uno-r4-wifi.jbo`)

```jbo
# Arduino UNO R4 WiFi — RA4M1 12x8 LED matrix corner frame
minde .matrix .clear fanmo minde.
minde .matrix .set be 0, 0, 1 fanmo minde.
minde .matrix .set be 0, 11, 1 fanmo minde.
minde .matrix .set be 7, 0, 1 fanmo minde.
minde .matrix .set be 7, 11, 1 fanmo minde.
minde .matrix .show fanmo minde.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
TARGET ?= uno-r4-wifi

.PHONY: all asm emit clean

all: uno-r4-wifi.S

asm: uno-r4-wifi.S

uno-r4-wifi.S: uno-r4-wifi.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: uno-r4-wifi.jbo
	$(JBOCC) --emit $<

clean:
	rm -f uno-r4-wifi.S uno-r4-wifi.o uno-r4-wifi.elf uno-r4-wifi.bin
```
