> [Examples Index](Examples) · [Types and Structs](Types-and-Structs) · [Functions and Operator Overloading](Functions-and-Operator-Overloading)

# Structs (`stura ... [vasru .t1, .t2] ... fanmo stura`)

Named struct types using Lojban **`stura`** (*struct*) with multi-word dotted names, closed by **`fanmo stura`** (*end struct*):

- **No template:** `stura .pos`
- **Single template:** `stura .point vasru .pos`
- **Multiple templates:** `stura .vec vasru .pos, .named`
- **Instantiation:** `cnino .vec v1.` (default `0`, `false`, `""`)
- **Operator overloading:** full binary and unary `pamei` overloads accepting and returning structs or primitive types

```sh
jbocc --run examples/struct/struct.jbo
# 5
# 7
# 9
# -1
# -2
# -3
# true
# false
# 32
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`struct.jbo`)

```jbo
# Structs with zero, one, or multiple templates (vasru) and full operator overloading (pamei).

# No template structs
stura .pos
    ckaji .x klesi du f64.
    ckaji .y klesi du f64.
fanmo stura.

stura .named
    ckaji .label klesi du .lerfu.
fanmo stura.

# Single template struct
stura .point vasru .pos
    ckaji .z klesi du f64.
fanmo stura.

# Multiple template structs
stura .vec vasru .pos, .named
    ckaji .z klesi du f64.
fanmo stura.

# Operator overloading on structs: binary '+', '==', '*', and unary '-'
pamei (a: .vec) + (b: .vec) .vec gasnu
    cnino .vec res.
    res.x = a.x sumji b.x.
    res.y = a.y sumji b.y.
    res.z = a.z sumji b.z.
    xruti res.
fanmo pamei.

pamei (a: .vec) == (b: .vec) jetnu gasnu
    xruti (a.x == b.x) && (a.y == b.y) && (a.z == b.z).
fanmo pamei.

pamei (a: .vec) * (b: .vec) f64 gasnu
    xruti a.x pilji b.x sumji a.y pilji b.y sumji a.z pilji b.z.
fanmo pamei.

pamei -(a: .vec) .vec gasnu
    cnino .vec res.
    res.x = 0 vimcu a.x.
    res.y = 0 vimcu a.y.
    res.z = 0 vimcu a.z.
    xruti res.
fanmo pamei.

cnino .vec v1.
v1.x = 1.
v1.y = 2.
v1.z = 3.

cnino .vec v2.
v2.x = 4.
v2.y = 5.
v2.z = 6.

cnino .vec sum.
sum = v1 sumji v2.
sum.x.
sum.y.
sum.z.

cnino .vec neg.
neg = -v1.
neg.x.
neg.y.
neg.z.

v1 == v1.
v1 == v2.
v1 pilji v2.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)

.PHONY: all run asm emit clean

all: struct-demo

struct-demo: struct.jbo
	$(JBOCC) $< -o $@

run: struct.jbo
	$(JBOCC) --run $<

asm: struct.S

struct.S: struct.jbo
	$(JBOCC) -S $< -o $@

emit: struct.jbo
	$(JBOCC) --emit $<

clean:
	rm -f struct-demo struct.S struct.o
```
