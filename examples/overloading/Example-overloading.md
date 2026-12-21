> [Examples Index](Examples) · [Types and Structs](Types-and-Structs) · [Functions and Operator Overloading](Functions-and-Operator-Overloading)

# Fixed-Width Types & Operator Overloading (`pamei`)

`jbocc` includes a formal static type system with fixed bit-sized numeric types (`i8`, `i16`, `i32`, `i64`, `u8`, `u16`, `u32`, `u64`, `f32`, `f64`, plus `jetnu`, `lerfu`, `noda`) and operator overloading for **all binary and unary operators across all types**:

```text
i32 a = 3.
i32 b = 4.

pamei (x: i32) + (y: i32) i32 gasnu
    xruti x * 10 + y.
fanmo pamei.

pamei -(v: i32) i32 gasnu
    xruti 0 - v * 2.
fanmo pamei.

a + b.   # 34
-a.      # -6
```

```sh
jbocc --run examples/overloading/overloading.jbo
# -128
# 255
# 1.5
# 34
# -6
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`overloading.jbo`)

```jbo
# Formal fixed bit-sized numeric types and operator overloading (pamei).

# Fixed bit-sized typed variables
i8 small = -128.
u8 byte = 255.
i32 a = 3.
i32 b = 4.
f32 half = 1.5.

# Overload binary '+' for (i32, i32) -> i32
pamei (x: i32) + (y: i32) i32 gasnu
    xruti x pilji 10 sumji y.
fanmo pamei.

# Overload unary '-' for (i32) -> i32
pamei -(v: i32) i32 gasnu
    xruti 0 vimcu v pilji 2.
fanmo pamei.

small.
byte.
half.
a sumji b.
-a.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)

.PHONY: all run asm emit clean

all: overloading-demo

overloading-demo: overloading.jbo
	$(JBOCC) $< -o $@

run: overloading.jbo
	$(JBOCC) --run $<

asm: overloading.S

overloading.S: overloading.jbo
	$(JBOCC) -S $< -o $@

emit: overloading.jbo
	$(JBOCC) --emit $<

clean:
	rm -f overloading-demo overloading.S overloading.o
```
