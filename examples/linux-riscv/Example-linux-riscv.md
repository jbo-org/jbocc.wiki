> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# Linux RISC-V 64 (RV64GC) (`linux-riscv`)

Static RV64GC LP64D syscall check.

```sh
jbocc --emit examples/linux-riscv/linux-riscv.jbo
jbocc --target linux-riscv -S examples/linux-riscv/linux-riscv.jbo -o linux-riscv.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`linux-riscv.jbo`)

```jbo
# Linux RISC-V 64 (RV64GC) — Static RV64GC LP64D syscall check
mi cusku lu linux riscv sixty four rvgc li'u.
64 pilji 4.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
TARGET ?= linux-riscv

.PHONY: all asm emit clean

all: linux-riscv.S

asm: linux-riscv.S

linux-riscv.S: linux-riscv.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: linux-riscv.jbo
	$(JBOCC) --emit $<

clean:
	rm -f linux-riscv.S linux-riscv.o linux-riscv.elf linux-riscv.bin
```
