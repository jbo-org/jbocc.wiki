> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# ESP32-S3 (`esp32-s3`)

ESP32-S3 OV2640 camera capture (LCD_CAM + GDMA).

```sh
jbocc --emit examples/esp32-s3/esp32-s3.jbo
jbocc --target esp32-s3 -S examples/esp32-s3/esp32-s3.jbo -o esp32-s3.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`esp32-s3.jbo`)

```jbo
# ESP32-S3 — ESP32-S3 OV2640 camera capture (LCD_CAM + GDMA)
minde .cam .sccb be 4, 5 fanmo minde.
minde .cam .sync be 15, 13, 6, 7 fanmo minde.
minde .cam .data be 11, 9, 8, 10, 12, 18, 17, 16 fanmo minde.
minde .cam .init be 10 fanmo minde.
minde .cam .capture fanmo minde.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
TARGET ?= esp32-s3

.PHONY: all asm emit clean

all: esp32-s3.S

asm: esp32-s3.S

esp32-s3.S: esp32-s3.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: esp32-s3.jbo
	$(JBOCC) --emit $<

clean:
	rm -f esp32-s3.S esp32-s3.o esp32-s3.elf esp32-s3.bin
```
