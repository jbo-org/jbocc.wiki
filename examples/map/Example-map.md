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

```jbo
# Heterogeneous map using Lojban cnino (new), mapti (map), klani (size).
# Both keys and values can be any type: string, number, or boolean.
cnino mapti foo.

cmima "name" pe foo = "jbocc".
cmima 42 pe foo = "answer".
cmima true pe foo = 100.
cmima 1 pe foo = go'i.
cmima lu greeting li'u pe foo = lu coi ro do li'u.

klani foo.
cmima "name" pe foo.
cmima 42 pe foo.
cmima true pe foo.
cmima 1 pe foo.
cmima lu greeting li'u pe foo.

# Numeric map values work directly in expressions.
cmima true pe foo sumji 23.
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
