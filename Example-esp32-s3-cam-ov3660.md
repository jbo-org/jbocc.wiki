> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# Waveshare ESP32-S3-CAM-OV3660 (`esp32-s3-cam-ov3660`)

S3-CAM OV3660 16-bit SCCB capture demo.

```sh
jbocc --emit examples/esp32-s3-cam-ov3660/esp32-s3-cam-ov3660.jbo
jbocc --target esp32-s3-cam-ov3660 -S examples/esp32-s3-cam-ov3660/esp32-s3-cam-ov3660.jbo -o esp32-s3-cam-ov3660.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`esp32-s3-cam-ov3660.jbo`)

```text
# Waveshare ESP32-S3-CAM-OV3660 — S3-CAM OV3660 16-bit SCCB capture demo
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
