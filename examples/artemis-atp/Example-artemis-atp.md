> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# SparkFun Artemis ATP (`artemis-atp`)

Apollo3 Cortex-M4F pin 47 LED pulse.

```sh
jbocc --emit examples/artemis-atp/artemis-atp.jbo
jbocc --target artemis-atp -S examples/artemis-atp/artemis-atp.jbo -o artemis-atp.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`artemis-atp.jbo`)

```jbo
# SparkFun Artemis ATP — Apollo3 Cortex-M4F pin 47 LED pulse
led = 47.
minde .gpio .output be led fanmo minde.
rapli.
minde .gpio .high be led fanmo minde.
minde .delay be 400 fanmo minde.
minde .gpio .low be led fanmo minde.
minde .delay be 400 fanmo minde.
fanmo rapli.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
TARGET ?= artemis-atp

.PHONY: all asm emit clean

all: artemis-atp.S

asm: artemis-atp.S

artemis-atp.S: artemis-atp.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: artemis-atp.jbo
	$(JBOCC) --emit $<

clean:
	rm -f artemis-atp.S artemis-atp.o artemis-atp.elf artemis-atp.bin
```
