> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# ADF4351 RF Signal Generator (`adf4351-rf`)

STM32 + ADF4351 3-wire SPI LE/CLK/DAT pulse.

```sh
jbocc --emit examples/adf4351-rf/adf4351-rf.jbo
jbocc --target adf4351-rf -S examples/adf4351-rf/adf4351-rf.jbo -o adf4351-rf.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`adf4351-rf.jbo`)

```jbo
# ADF4351 RF Signal Generator — STM32 + ADF4351 3-wire SPI LE/CLK/DAT pulse
le = 4.
clk = 5.
dat = 7.
minde .gpio .output be le fanmo minde.
minde .gpio .output be clk fanmo minde.
minde .gpio .output be dat fanmo minde.
minde .gpio .high be le fanmo minde.
minde .delay be 10 fanmo minde.
minde .gpio .low be le fanmo minde.
minde .gpio .high be clk fanmo minde.
minde .gpio .low be clk fanmo minde.
minde .gpio .high be le fanmo minde.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
TARGET ?= adf4351-rf

.PHONY: all asm emit clean

all: adf4351-rf.S

asm: adf4351-rf.S

adf4351-rf.S: adf4351-rf.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: adf4351-rf.jbo
	$(JBOCC) --emit $<

clean:
	rm -f adf4351-rf.S adf4351-rf.o adf4351-rf.elf adf4351-rf.bin
```
