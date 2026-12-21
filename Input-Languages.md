# Input Token Languages (`-il` / `--input-language`)

*(v0.7.0)* Use `-il LANG` or `--input-language LANG` to write `jbocc` programs using an alternate keyword token table instead of canonical Lojban. See [Example-english](Example-english).

## Supported Values

| Value | Description |
|---|---|
| `jbo` *(default)* | Canonical Lojban tokens (`lang/jbo.json`). |
| `en` | Built-in English keyword mapping (`lang/en.json`). Works standalone with no external files. |
| `path/to/lang.json` | Custom JSON token file conforming to `schema/language.schema.json`. |

## Example (`-il en`)

```text
function .main() returns void does print "Hello, world!". return nothing. end function
```

```sh
jbocc --run -il en examples/english/english.jbo
jbocc --run --input-language en examples/english/english.jbo
jbocc --run -il lang/en.json examples/english/english.jbo
# Hello, world!
```

> **v0.7.1:** Standalone `cusku` / `print` accepts **only** quoted strings (`"..."`, `lu ... li'u`) or `.lerfu` string variables. Bare unquoted words are rejected with a compile error rather than printed literally. Bare expressions without an explicit `cusku` / `print` statement print only when the global **`EVAL`** flag is true (`--run`); compiling (`-S`, `-c`, `--wasm`, or linking) leaves `EVAL` false.

## How It Works

The token rewriter (`src/lang.c`) runs after comment stripping and lowercasing (while preserving case inside `"..."` string literals). It maps whole words outside `#` comments, quoted strings (`"..."`, `lu ... li'u`), and dotted identifiers (`.name`, `obj.field`) into canonical Lojban keywords before parsing. Every compiler mode (`--run`, `--emit`, `--wasm`, `-S`, `-c`, native link) and all 78 targets work identically.

## JSON Schema (`schema/language.schema.json`)

Every language file conforms to Draft 2020-12 JSON Schema with required properties `code`, `name`, and `tokens` (mapping canonical Lojban keyword → alternate token string).

| Lojban | English (`en`) |
|---|---|
| `fancu` | `function` (also `func`) |
| `gasnu` | `does` (also `do`) |
| `fanmo` | `end` |
| `xruti` | `return` |
| `du` / `jalge` | `is` / `returns` |
| `ganai` / `gi` | `if` / `then` |
| `cabna` / `ro` / `vi` / `rapli` | `while` / `for` / `in` / `loop` |
| `stura` / `pamei` | `struct` / `operator` |
| `cnino` / `vasru` | `new` / `contains` |
| `liste` / `porsi` / `mapti` | `array` / `list` / `map` |
| `jmina` / `klani` | `append` / `len` |
| `girzu` / `pilno` | `package` / `use` |
| `pe` / `fi` / `sevzi` | `of` / `on` (also `to`) / `self` |
| `sumji` / `vimcu` / `pilji` / `dilcu` / `tenfa` | `plus` / `minus` / `times` / `divided by` / `exponent` *(symbols `+`, `-`, `*`, `/`, `**` also accepted)* |
| `sepi` / `e` | `expects` / `and` *(parentheses `(...)` and commas also accepted)* |
| `namcu` / `jetnu` / `lerfu` / `noda` | `num` / `bool` / `str` / `nothing` (`void`) |
| `tu'e` / `tu'u` | `begin` / `finish` |
| `cusku` | `print` (also `say`) |
