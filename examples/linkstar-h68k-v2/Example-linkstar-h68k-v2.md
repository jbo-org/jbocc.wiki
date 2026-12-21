> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# LinkStar-H68K V2 (`linkstar-h68k-v2`)

RK3568 4-core A55, 2.5GbE, 4GB RAM, 32GB eMMC check.

```sh
jbocc --emit examples/linkstar-h68k-v2/linkstar-h68k-v2.jbo
jbocc --target linkstar-h68k-v2 -S examples/linkstar-h68k-v2/linkstar-h68k-v2.jbo -o linkstar-h68k-v2.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`linkstar-h68k-v2.jbo`)

```jbo
# LinkStar-H68K V2 — RK3568 4-core A55, 2.5GbE, 4GB RAM, 32GB eMMC check
mi cusku lu linkstar rk router openwrt armbian li'u.
4 pilji 1024.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
TARGET ?= linkstar-h68k-v2

.PHONY: all asm emit clean

all: linkstar-h68k-v2.S

asm: linkstar-h68k-v2.S

linkstar-h68k-v2.S: linkstar-h68k-v2.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: linkstar-h68k-v2.jbo
	$(JBOCC) --emit $<

clean:
	rm -f linkstar-h68k-v2.S linkstar-h68k-v2.o linkstar-h68k-v2.elf linkstar-h68k-v2.bin
```
