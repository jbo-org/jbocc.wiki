> [Examples Index](Examples) · [Functions and Operator Overloading](Functions-and-Operator-Overloading) · [Types and Structs](Types-and-Structs)

# Methods (`pe` and `gasnu ... fi`)

Demonstrates natural-language method definitions and calls introduced in **v0.5.1**:

- Define methods on any struct or formal primitive type with `fancu .name(args) pe <type> <ret_type> gasnu ... fanmo fancu.`
- Call methods on an instance or value with `gasnu .name(args) fi <receiver>.`
- Inside a method body, `sevzi` aliases the receiver directly — mutations to `sevzi.<field>` persist in place.
- Methods defined on `vasru` template structs are automatically inherited by composing structs.

## Run

```sh
jbocc --run methods.jbo
```

Expected output:

```text
6
6
true
0
false
42
```

## Source (`methods.jbo`)

```jbo
stura .tree
    ckaji .wood klesi du f64.
fanmo stura.

stura .oak .tree vasru .tree
    ckaji .hardness klesi du f64.
fanmo stura.

fancu .chop .wood sepi n pe .tree f64 gasnu
    sevzi.wood -= n.
    xruti sevzi.wood.
fanmo fancu.

fancu .is .standing sepi pe .tree jetnu gasnu
    xruti sevzi.wood > 0.
fanmo fancu.

fancu .double sepi pe f64 f64 gasnu
    xruti sevzi pilji 2.
fanmo fancu.

cnino .oak .tree myOak.
myOak.wood = 10.
myOak.hardness = 3.

remaining = gasnu .chop .wood be 4 fi myOak.
remaining.
myOak.wood.
gasnu .is .standing fi myOak.
gasnu .chop .wood be 6 fi myOak.
gasnu .is .standing fi myOak.
gasnu .double fi 21.
```

## Makefile

```makefile
JBOCC ?= ../../build/jbocc

all:
	$(JBOCC) methods.jbo -o methods

run:
	$(JBOCC) --run methods.jbo

asm:
	$(JBOCC) -S methods.jbo -o methods.S

run-wasm:
	$(JBOCC) --wasm methods.wasm methods.jbo
	node ../run.mjs methods.wasm

clean:
	rm -f methods methods.S methods.o methods.wasm
```
