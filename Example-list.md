> [Examples Index](Examples) · [Collections](Collections)

# Lists (`cnino porsi <name>`)

Compile-time **heterogeneous** (any-type) dynamic lists using Lojban keywords:

- `cnino porsi <name>.` — declare a new empty list (**new list** `<name>`)
- `cnino porsi <name> vasru <n>.` — optionally pre-size with `<n>` empty elements
- `jmina <name> <value>.` — append a value of any type (`namcu`, `lerfu`, `jetnu`)
- `<name>[i] = <value>.` — assign any type to numeric index `i` (auto-grows up to 4096 elements)
- `<name>[i].` — read/print element `i` (numeric/Boolean elements also work inside expressions)
- `klani <name>.` — print list length

```sh
jbocc --run examples/list/list.jbo
# 5
# mixed list
# 42
# true
# 3.5
# true
# 45.5
```

See the [examples index](Examples) and [language reference](Language-Specification).

## Source (`list.jbo`)

```text
# Heterogeneous dynamic list using Lojban cnino (new), porsi (list), jmina (append), klani (length).
cnino porsi foo.

foo[0] = lu mixed list li'u.
foo[1] = 42.
foo[2] = true.
jmina foo 3.5.
jmina foo go'i.

klani foo.
foo[0].
foo[1].
foo[2].
foo[3].
foo[4].

# Numeric elements can participate directly in math expressions.
foo[1] + foo[3].
```

## Makefile

```makefile
JBOCC ?= $(if $(wildcard ../../build/jbocc),../../build/jbocc,jbocc)

.PHONY: all run asm emit clean

all: list-demo

list-demo: list.jbo
	$(JBOCC) $< -o $@

run: list.jbo
	$(JBOCC) --run $<

asm: list.S

list.S: list.jbo
	$(JBOCC) -S $< -o $@

emit: list.jbo
	$(JBOCC) --emit $<

clean:
	rm -f list-demo list.S list.o
```
