> [Examples Index](Examples) · [Input Languages](Input-Languages) · [Targets and CLI Reference](Targets-and-CLI-Reference)

# English Input Language (`-il en`)

Demonstrates selecting an alternate input token language with `-il` / `--input-language` using the formal JSON Schema ([schema/language.schema.json](https://github.com/SamSoupSauce/jbocc/blob/main/schema/language.schema.json)) and built-in/external English token table ([lang/en.json](https://github.com/SamSoupSauce/jbocc/blob/main/lang/en.json)).

## Run

```sh
jbocc --run -il en english.jbo
jbocc --run --input-language en english.jbo
jbocc --run -il ../../lang/en.json english.jbo
```

Expected output:

```text
Hello, world!
```

## Source (`english.jbo`)

```text
function .main() returns void does
print "Hello, world!".
return nothing.
end function
```

## Makefile

```makefile
JBOCC ?= ../../build/jbocc

all:
	$(JBOCC) -il en english.jbo -o english

run:
	$(JBOCC) --run -il en english.jbo

asm:
	$(JBOCC) -S -il en english.jbo -o english.S

run-wasm:
	$(JBOCC) --wasm english.wasm -il en english.jbo
	node ../run.mjs english.wasm

clean:
	rm -f english english.S english.o english.wasm
```
