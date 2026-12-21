> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# ESP32-S3-N16R8 (`esp32-s3-n16r8`)

S3-N16R8 external antenna switch + OV3660 16-bit SCCB capture.

```sh
jbocc --emit examples/esp32-s3-n16r8/esp32-s3-n16r8.jbo
jbocc --target esp32-s3-n16r8 -S examples/esp32-s3-n16r8/esp32-s3-n16r8.jbo -o esp32-s3-n16r8.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`esp32-s3-n16r8.jbo`)

```text
# ESP32-S3-N16R8 — S3-N16R8 external antenna switch + OV3660 16-bit SCCB capture
.antenna .mode(3, 1).
.cam .sensor(3660).
.cam .sccb(4, 5).
.cam .sync(15, 13, 6, 7).
.cam .data(11, 9, 8, 10, 12, 18, 17, 16).
.cam .init(10).
.cam .capture().
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
TARGET ?= esp32-s3-n16r8

.PHONY: all asm emit clean

all: esp32-s3-n16r8.S

asm: esp32-s3-n16r8.S

esp32-s3-n16r8.S: esp32-s3-n16r8.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: esp32-s3-n16r8.jbo
	$(JBOCC) --emit $<

clean:
	rm -f esp32-s3-n16r8.S esp32-s3-n16r8.o esp32-s3-n16r8.elf esp32-s3-n16r8.bin
```
