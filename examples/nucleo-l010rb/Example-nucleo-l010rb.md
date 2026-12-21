> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# ST NUCLEO-L010RB (`nucleo-l010rb`)

STM32L010RB Nucleo-64 LD2 (PA5) blink.

```sh
jbocc --emit examples/nucleo-l010rb/nucleo-l010rb.jbo
jbocc --target nucleo-l010rb -S examples/nucleo-l010rb/nucleo-l010rb.jbo -o nucleo-l010rb.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`nucleo-l010rb.jbo`)

```jbo
# ST NUCLEO-L010RB — STM32L010RB Nucleo-64 LD2 (PA5) blink
ld2 = 5.
minde .gpio .output be ld2 fanmo minde.
rapli.
minde .gpio .high be ld2 fanmo minde.
minde .delay be 500 fanmo minde.
minde .gpio .low be ld2 fanmo minde.
minde .delay be 500 fanmo minde.
fanmo rapli.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
TARGET ?= nucleo-l010rb

.PHONY: all asm emit clean

all: nucleo-l010rb.S

asm: nucleo-l010rb.S

nucleo-l010rb.S: nucleo-l010rb.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: nucleo-l010rb.jbo
	$(JBOCC) --emit $<

clean:
	rm -f nucleo-l010rb.S nucleo-l010rb.o nucleo-l010rb.elf nucleo-l010rb.bin
```
