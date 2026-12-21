> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# Linux PowerPC64 LE (`linux-ppc64le`)

PowerPC64 LE ELFv2 TOC-relative puts check.

```sh
jbocc --emit examples/linux-ppc64le/linux-ppc64le.jbo
jbocc --target linux-ppc64le -S examples/linux-ppc64le/linux-ppc64le.jbo -o linux-ppc64le.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`linux-ppc64le.jbo`)

```jbo
# Linux PowerPC64 LE — PowerPC64 LE ELFv2 TOC-relative puts check
mi cusku lu linux powerpc sixty four le li'u.
64 pilji 2.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
TARGET ?= linux-ppc64le

.PHONY: all asm emit clean

all: linux-ppc64le.S

asm: linux-ppc64le.S

linux-ppc64le.S: linux-ppc64le.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: linux-ppc64le.jbo
	$(JBOCC) --emit $<

clean:
	rm -f linux-ppc64le.S linux-ppc64le.o linux-ppc64le.elf linux-ppc64le.bin
```
