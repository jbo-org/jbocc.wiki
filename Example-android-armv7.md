> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# Android ARMv7 (armeabi-v7a) (`android-armv7`)

Android NDK armeabi-v7a ELF host check.

```sh
jbocc --emit examples/android-armv7/android-armv7.jbo
jbocc --target android-armv7 -S examples/android-armv7/android-armv7.jbo -o android-armv7.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`android-armv7.jbo`)

```text
# Android ARMv7 (armeabi-v7a) — Android NDK armeabi-v7a ELF host check
mi cusku lu android arm seven ndk abi li'u.
32.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
TARGET ?= android-armv7

.PHONY: all asm emit clean

all: android-armv7.S

asm: android-armv7.S

android-armv7.S: android-armv7.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: android-armv7.jbo
	$(JBOCC) --emit $<

clean:
	rm -f android-armv7.S android-armv7.o android-armv7.elf android-armv7.bin
```
