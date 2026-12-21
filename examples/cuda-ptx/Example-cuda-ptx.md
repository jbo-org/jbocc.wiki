> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# NVIDIA CUDA PTX (`cuda-ptx`)

PTX 7.0 sm_50 kernel emitting global byte array via vprintf.

```sh
jbocc --emit examples/cuda-ptx/cuda-ptx.jbo
jbocc --target cuda-ptx -S examples/cuda-ptx/cuda-ptx.jbo -o cuda-ptx.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`cuda-ptx.jbo`)

```jbo
# NVIDIA CUDA PTX — PTX 7.0 sm_50 kernel emitting global byte array via vprintf
mi cusku lu cuda ptx kernel vprintf demo li'u.
32 pilji 32.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
TARGET ?= cuda-ptx

.PHONY: all asm emit clean

all: cuda-ptx.S

asm: cuda-ptx.S

cuda-ptx.S: cuda-ptx.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: cuda-ptx.jbo
	$(JBOCC) --emit $<

clean:
	rm -f cuda-ptx.S cuda-ptx.o cuda-ptx.elf cuda-ptx.bin
```
