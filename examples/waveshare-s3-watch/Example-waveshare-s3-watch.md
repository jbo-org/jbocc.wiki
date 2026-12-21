> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# Waveshare S3 2.06" Watch (`waveshare-s3-watch`)

S3R8 32MB Flash watch GPIO 21 haptic/LED pulse.

```sh
jbocc --emit examples/waveshare-s3-watch/waveshare-s3-watch.jbo
jbocc --target waveshare-s3-watch -S examples/waveshare-s3-watch/waveshare-s3-watch.jbo -o waveshare-s3-watch.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`waveshare-s3-watch.jbo`)

```jbo
# Waveshare S3 2.06" Watch — S3R8 32MB Flash watch GPIO 21 haptic/LED pulse
led = 21.
minde .gpio .output be led fanmo minde.
rapli.
minde .gpio .high be led fanmo minde.
minde .delay be 150 fanmo minde.
minde .gpio .low be led fanmo minde.
minde .delay be 850 fanmo minde.
fanmo rapli.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
TARGET ?= waveshare-s3-watch

.PHONY: all asm emit clean

all: waveshare-s3-watch.S

asm: waveshare-s3-watch.S

waveshare-s3-watch.S: waveshare-s3-watch.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: waveshare-s3-watch.jbo
	$(JBOCC) --emit $<

clean:
	rm -f waveshare-s3-watch.S waveshare-s3-watch.o waveshare-s3-watch.elf waveshare-s3-watch.bin
```
