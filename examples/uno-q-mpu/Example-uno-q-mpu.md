> [Examples Index](Examples) · [Targets and CLI Reference](Targets-and-CLI-Reference) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# Arduino UNO Q MPU (`uno-q-mpu`)

Qualcomm QRB2210 Debian ARM64 MPU + Modulino Qwiic note.

```sh
jbocc --emit examples/uno-q-mpu/uno-q-mpu.jbo
jbocc --target uno-q-mpu -S examples/uno-q-mpu/uno-q-mpu.jbo -o uno-q-mpu.S
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`uno-q-mpu.jbo`)

```jbo
# Arduino UNO Q MPU — Qualcomm QRB2210 Debian ARM64 MPU + Modulino Qwiic note
mi cusku lu arduino uno q linux mpu li'u.
4 pilji 1024.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)
TARGET ?= uno-q-mpu

.PHONY: all asm emit clean

all: uno-q-mpu.S

asm: uno-q-mpu.S

uno-q-mpu.S: uno-q-mpu.jbo
	$(JBOCC) --target $(TARGET) -S $< -o $@

emit: uno-q-mpu.jbo
	$(JBOCC) --emit $<

clean:
	rm -f uno-q-mpu.S uno-q-mpu.o uno-q-mpu.elf uno-q-mpu.bin
```
