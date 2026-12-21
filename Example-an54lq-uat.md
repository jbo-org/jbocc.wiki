> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# Raytac AN54LQ-UAT (`an54lq-uat`)

nRF54L15 BLE 6.0 u.FL AT module P1.07 pulse.

```sh
jbocc --emit examples/an54lq-uat/an54lq-uat.jbo
jbocc --target an54lq-uat -S examples/an54lq-uat/an54lq-uat.jbo -o an54lq-uat.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`an54lq-uat.jbo`)

```text
# Raytac AN54LQ-UAT — nRF54L15 BLE 6.0 u.FL AT module P1.07 pulse
led = 7.
.gpio .output(led).
rapli.
.gpio .high(led).
.delay(150).
.gpio .low(led).
.delay(600).
fanmo rapli.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
TARGET ?= an54lq-uat

.PHONY: all asm emit clean

all: an54lq-uat.S

asm: an54lq-uat.S

an54lq-uat.S: an54lq-uat.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: an54lq-uat.jbo
	$(JBOCC) --emit $<

clean:
	rm -f an54lq-uat.S an54lq-uat.o an54lq-uat.elf an54lq-uat.bin
```
