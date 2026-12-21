> [Examples Index](Examples) · [Collections](Collections)

# Maps (`cnino mapti <name>`)

Compile-time **heterogeneous** key-value maps using Lojban keywords — **both keys and values can be any type** (strings, numbers, or Booleans):

- `cnino mapti <name>.` — declare a new empty map (**new map** `<name>`)
- `<name>[<key>] = <value>.` — insert or update an entry (`<key>` and `<value>` may be strings, numbers, or Booleans)
- `<name>[<key>].` — look up and print the value (prints an empty line if absent; numeric/Boolean values also work inline inside expressions)
- `klani <name>.` — print the number of entries

Keys are compared by both **type and value** (so `1`, `true`, and `"1"` are distinct keys).

```sh
jbocc --run examples/map/map.jbo
# 5
# jbocc
# answer
# 100
# true
# coi ro do
# 123
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`map.jbo`)

```text
# Heterogeneous map using Lojban cnino (new), mapti (map), klani (size).
# Both keys and values can be any type: string, number, or boolean.
cnino mapti foo.

foo["name"] = "jbocc".
foo[42] = "answer".
foo[true] = 100.
foo[1] = go'i.
foo[lu greeting li'u] = lu coi ro do li'u.

klani foo.
foo["name"].
foo[42].
foo[true].
foo[1].
foo[lu greeting li'u].

# Numeric map values work directly in expressions.
foo[true] + 23.
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)

.PHONY: all run asm emit clean

all: map-demo

map-demo: map.jbo
	$(JBOCC) $< -o $@

run: map.jbo
	$(JBOCC) --run $<

asm: map.S

map.S: map.jbo
	$(JBOCC) -S $< -o $@

emit: map.jbo
	$(JBOCC) --emit $<

clean:
	rm -f map-demo map.S map.o
```
