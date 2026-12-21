> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# Waveshare S3 1.69" E6 e-Paper (`waveshare-s3-epaper`)

S3 Spectra 6 full-color e-paper init(3) & clear.

```sh
jbocc --emit examples/waveshare-s3-epaper/waveshare-s3-epaper.jbo
jbocc --target waveshare-s3-epaper -S examples/waveshare-s3-epaper/waveshare-s3-epaper.jbo -o waveshare-s3-epaper.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`waveshare-s3-epaper.jbo`)

```jbo
# Waveshare S3 1.69" E6 e-Paper — S3 Spectra 6 full-color e-paper init(3) & clear
minde .display .spi be 10, 11, 12, 13, 14 fanmo minde.
minde .display .init be 3 fanmo minde.
minde .display .clear be 0 fanmo minde.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
TARGET ?= waveshare-s3-epaper

.PHONY: all asm emit clean

all: waveshare-s3-epaper.S

asm: waveshare-s3-epaper.S

waveshare-s3-epaper.S: waveshare-s3-epaper.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: waveshare-s3-epaper.jbo
	$(JBOCC) --emit $<

clean:
	rm -f waveshare-s3-epaper.S waveshare-s3-epaper.o waveshare-s3-epaper.elf waveshare-s3-epaper.bin
```
