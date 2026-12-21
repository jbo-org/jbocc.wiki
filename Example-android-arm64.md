> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# Android ARM64 (arm64-v8a) (`android-arm64`)

Android NDK arm64-v8a ELF host check.

```sh
jbocc --emit examples/android-arm64/android-arm64.jbo
jbocc --target android-arm64 -S examples/android-arm64/android-arm64.jbo -o android-arm64.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`android-arm64.jbo`)

```text
# Android ARM64 (arm64-v8a) — Android NDK arm64-v8a ELF host check
mi cusku lu android arm sixty four ndk li'u.
64.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
TARGET ?= android-arm64

.PHONY: all asm emit clean

all: android-arm64.S

asm: android-arm64.S

android-arm64.S: android-arm64.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: android-arm64.jbo
	$(JBOCC) --emit $<

clean:
	rm -f android-arm64.S android-arm64.o android-arm64.elf android-arm64.bin
```
