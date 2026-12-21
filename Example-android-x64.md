> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# Android x86_64 (`android-x64`)

Android NDK x86_64 emulator/device check.

```sh
jbocc --emit examples/android-x64/android-x64.jbo
jbocc --target android-x64 -S examples/android-x64/android-x64.jbo -o android-x64.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`android-x64.jbo`)

```text
# Android x86_64 — Android NDK x86_64 emulator/device check
mi cusku lu android x sixty four ndk li'u.
64.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
TARGET ?= android-x64

.PHONY: all asm emit clean

all: android-x64.S

asm: android-x64.S

android-x64.S: android-x64.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: android-x64.jbo
	$(JBOCC) --emit $<

clean:
	rm -f android-x64.S android-x64.o android-x64.elf android-x64.bin
```
