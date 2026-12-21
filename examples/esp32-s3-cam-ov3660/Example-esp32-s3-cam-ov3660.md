> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# Waveshare ESP32-S3-CAM-OV3660 (`esp32-s3-cam-ov3660`)

S3-CAM OV3660 16-bit SCCB capture demo.

```sh
jbocc --emit examples/esp32-s3-cam-ov3660/esp32-s3-cam-ov3660.jbo
jbocc --target esp32-s3-cam-ov3660 -S examples/esp32-s3-cam-ov3660/esp32-s3-cam-ov3660.jbo -o esp32-s3-cam-ov3660.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`esp32-s3-cam-ov3660.jbo`)

```jbo
# Waveshare ESP32-S3-CAM-OV3660 — S3-CAM OV3660 16-bit SCCB capture demo
minde .cam .sensor be 3660 fanmo minde.
minde .cam .sccb be 4, 5 fanmo minde.
minde .cam .sync be 15, 13, 6, 7 fanmo minde.
minde .cam .data be 11, 9, 8, 10, 12, 18, 17, 16 fanmo minde.
minde .cam .init be 10 fanmo minde.
minde .cam .capture fanmo minde.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
TARGET ?= esp32-s3-cam-ov3660

.PHONY: all asm emit clean

all: esp32-s3-cam-ov3660.S

asm: esp32-s3-cam-ov3660.S

esp32-s3-cam-ov3660.S: esp32-s3-cam-ov3660.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: esp32-s3-cam-ov3660.jbo
	$(JBOCC) --emit $<

clean:
	rm -f esp32-s3-cam-ov3660.S esp32-s3-cam-ov3660.o esp32-s3-cam-ov3660.elf esp32-s3-cam-ov3660.bin
```
