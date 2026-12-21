> [Examples Index](Examples) · [Collections](Collections)

# Arrays (`cnino liste ... [vasru n] <type>`)

Compile-time **homogeneous** (single-type) arrays using Lojban keywords:

- `cnino liste <name> vasru <n> <type>.` — declare array with `<n>` default-initialized elements
- `cnino liste <name> <type>.` — declare empty array (length `0`)
- `klani <name>.` — print array length
- `<name>[i] = <value>.` — assign element (bounds- and type-checked)
- `<name>[i].` — read/print element (also usable inside math/Boolean/conditional expressions for numeric and Boolean arrays)

Supported element types (one type per array):
- `lerfu` (`string`, `strings`, `text`) — default `""`
- `namcu` (`number`, `numbers`, `int`, `ints`, `float`, `floats`) — default `0`
- `jetnu` (`bool`, `bools`, `boolean`, `booleans`) — default `false`

```sh
jbocc --run examples/array/array.jbo
# 12
# hello world
# lojban array
# 70
# true
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`array.jbo`)

```jbo
# Homogeneous arrays using Lojban cnino (new), liste (array), vasru (contains), klani (length).
# Types: lerfu (string), namcu (number), jetnu (boolean).

cnino liste foo vasru 12 lerfu.
cmima 0 pe foo = lu hello world li'u.
cmima 1 pe foo = lu lojban array li'u.
klani foo.
cmima 0 pe foo.
cmima 1 pe foo.

cnino liste nums vasru 5 namcu.
ro i = 0; i < 5; i += 1 gasnu
    cmima i pe nums = i pilji 10.
fanmo ro.
cmima 0 pe nums sumji cmima 3 pe nums sumji cmima 4 pe nums.

cnino liste flags vasru 3 jetnu.
cmima 0 pe flags = true.
cmima 2 pe flags = go'i.
ganai cmima 0 pe flags && !cmima 1 pe flags gi
    cmima 2 pe flags.
fanmo ganai.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)

.PHONY: all run asm emit clean

all: array-demo

array-demo: array.jbo
	$(JBOCC) $< -o $@

run: array.jbo
	$(JBOCC) --run $<

asm: array.S

array.S: array.jbo
	$(JBOCC) -S $< -o $@

emit: array.jbo
	$(JBOCC) --emit $<

clean:
	rm -f array-demo array.S array.o
```
