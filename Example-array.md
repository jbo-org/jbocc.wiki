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

```text
# Homogeneous arrays using Lojban cnino (new), liste (array), vasru (contains), klani (length).
# Types: lerfu (string), namcu (number), jetnu (boolean).

cnino liste foo vasru 12 lerfu.
foo[0] = lu hello world li'u.
foo[1] = lu lojban array li'u.
klani foo.
foo[0].
foo[1].

cnino liste nums vasru 5 namcu.
ro i = 0; i < 5; i += 1 gasnu
    nums[i] = i * 10.
fanmo ro.
nums[0] + nums[3] + nums[4].

cnino liste flags vasru 3 jetnu.
flags[0] = true.
flags[2] = go'i.
ganai flags[0] && !flags[1] gi
    flags[2].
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
