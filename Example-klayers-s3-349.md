> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# KLAYERS S3 3.49" IPS (`klayers-s3-349`)

S3 172x640 IPS touchscreen display init(4) & clear.

```sh
jbocc --emit examples/klayers-s3-349/klayers-s3-349.jbo
jbocc --target klayers-s3-349 -S examples/klayers-s3-349/klayers-s3-349.jbo -o klayers-s3-349.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`klayers-s3-349.jbo`)

```text
# KLAYERS S3 3.49" IPS — S3 172x640 IPS touchscreen display init(4) & clear
.display .spi(10, 11, 12, 13, 14).
.display .init(4).
.display .clear(0).
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
TARGET ?= klayers-s3-349

.PHONY: all asm emit clean

all: klayers-s3-349.S

asm: klayers-s3-349.S

klayers-s3-349.S: klayers-s3-349.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: klayers-s3-349.jbo
	$(JBOCC) --emit $<

clean:
	rm -f klayers-s3-349.S klayers-s3-349.o klayers-s3-349.elf klayers-s3-349.bin
```
