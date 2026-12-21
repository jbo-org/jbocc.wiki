> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# Android x86 (i686) (`android-x86`)

Android NDK 32-bit x86 cdecl ELF check.

```sh
jbocc --emit examples/android-x86/android-x86.jbo
jbocc --target android-x86 -S examples/android-x86/android-x86.jbo -o android-x86.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`android-x86.jbo`)

```text
# Android x86 (i686) — Android NDK 32-bit x86 cdecl ELF check
mi cusku lu android thirty two x ndk li'u.
32.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
TARGET ?= android-x86

.PHONY: all asm emit clean

all: android-x86.S

asm: android-x86.S

android-x86.S: android-x86.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: android-x86.jbo
	$(JBOCC) --emit $<

clean:
	rm -f android-x86.S android-x86.o android-x86.elf android-x86.bin
```
