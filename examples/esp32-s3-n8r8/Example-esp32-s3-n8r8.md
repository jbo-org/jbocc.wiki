> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# ESP32-S3-N8R8 (`esp32-s3-n8r8`)

S3 DevKitC-1 N8R8 onboard RGB/LED GPIO 48 pulse.

```sh
jbocc --emit examples/esp32-s3-n8r8/esp32-s3-n8r8.jbo
jbocc --target esp32-s3-n8r8 -S examples/esp32-s3-n8r8/esp32-s3-n8r8.jbo -o esp32-s3-n8r8.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`esp32-s3-n8r8.jbo`)

```jbo
# ESP32-S3-N8R8 — S3 DevKitC-1 N8R8 onboard RGB/LED GPIO 48 pulse
led = 48.
minde .gpio .output be led fanmo minde.
rapli.
minde .gpio .high be led fanmo minde.
minde .delay be 500 fanmo minde.
minde .gpio .low be led fanmo minde.
minde .delay be 500 fanmo minde.
fanmo rapli.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
TARGET ?= esp32-s3-n8r8

.PHONY: all asm emit clean

all: esp32-s3-n8r8.S

asm: esp32-s3-n8r8.S

esp32-s3-n8r8.S: esp32-s3-n8r8.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: esp32-s3-n8r8.jbo
	$(JBOCC) --emit $<

clean:
	rm -f esp32-s3-n8r8.S esp32-s3-n8r8.o esp32-s3-n8r8.elf esp32-s3-n8r8.bin
```
