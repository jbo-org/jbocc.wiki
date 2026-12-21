# Language Specification Overview

`jbocc` compiles a small subset of [Lojban](https://www.lojban.org/) extended with compile-time computation, static typing, structs, collections, and bare-metal hardware operations. All facts, queries, math expressions, control flow, functions, collections, and structs are validated and folded **at compile time**.

## Compilation Model

1. **Read & normalize** the entire source file (or `--eval` string / stdin) before execution or code generation.
2. **Parse & compile sentences** into an instruction stream (`ASSERT`, `ASK`, `FIND`, `TEST`, `PRINT`, `ENTER`, `LEAVE`, and device opcodes).
3. **Evaluate / emit**:
   - `--run`: sets the global `EVAL` flag to `1`, evaluates the program, and prints both explicit `cusku`/`print` output and bare expression results.
   - `--emit`: prints the lowered instruction listing (device ops, scopes, assertions, prints). `test` expressions are rejected in `--emit` mode.
   - `--wasm FILE`: compiles with `EVAL = 0` to a portable WebAssembly module exporting `memory` and `run()` and importing `env.write(ptr, len)`.
   - `-S` / `-c` / default: compiles with `EVAL = 0` to native assembly, optionally invoking the target assembler/linker directly (no intermediate C). Bare expressions do not emit output without an explicit `cusku` / `print` statement.

Hardware operations (GPIO, delay, `rapli`, camera, display, LED matrix, RF, LoRa, servo/motor) are folded for their arguments once, then emitted to execute at runtime on the selected microcontroller target. Direct execution (`--run`), desktop binaries, and WebAssembly reject hardware operations.

## Sentence Separation & Lexical Rules

- **Case insensitivity**: Language keywords, predicates, terms, and dotted identifiers are case-insensitive.
- **Comments**: `#` starts a comment that runs to the physical end of the line.
- **Blank lines**: Ignored.
- **Whitespace**: Any uninterrupted run of whitespace (space, tab, newline, or any combination of those) separates keywords and tokens, as long as there is at least one.
- **Period-delimited mode**: When a source contains full-stop separators (`.`), newlines act as whitespace everywhere except inside a token or after `#`. The final period is optional.
  - Decimal points (e.g., `3.14`), leading dots in names (e.g., `.square`), and the Lojban separator `.i` are preserved.
  - Separate a number from a following numeric statement with a space after the period: `1. 2.`.
  - Use a separate full stop before a dotted call: `x = 2. .square(x).`.
- **Newline-delimited compatibility mode**: Sources without full-stop separators use the original newline-separated syntax. Natural sentences can still use whitespace-delimited `.i`.

## Key Terminology

| Term | Meaning in jbocc |
|---|---|
| **bridi** | A predication (statement asserting or querying a relation). |
| **sumti** | Argument terms of a bridi (`mi`, `do`, `ti`, `ta`, `tu`, or `ma`). |
| **selbri** | Predicate expression (a single brivla or a two-word tanru, optionally modified by `je'a`/`se`). |
| **brivla** | Predicate word — classified as `gismu` (root), `lujvo` (compound), or `fu'ivla` (borrowing) in `include/brivla.h`. |
| **gismu** | Five-letter Lojban root word. `include/gismu.h` catalogs all 1,342 official headwords (from the 1994-09-26 list, excluding 94 shorter entries) for diagnostics. |
| **cmavo** | Grammatical structure words (`SE`, `NAhE`, `NA` in `include/cmavo.h`). |
| **tanru** | Two-predicate combination forming a distinct opaque binary relation. |

## Compiler Limits

| Feature | Limit |
|---|---|
| Sentence length (after normalization) | 1,024 bytes |
| Instruction storage | Up to 1,048,576 instructions |
| Quoted print text | 1–11 words, up to 127 characters |
| Boolean `test` expression depth | 64 levels (including parentheses) |
| Boolean `test` expression nodes | 65,536 across the file |
| Lexical `tu'e`/`tu'u` scope nesting | 64 levels |
| `ganai` (`if`) nesting | 64 levels |
| Loop nesting (`cabna`, `ro`, `gasnu`) | 16 levels |
| Loop body size | 256 statements |
| Total loop iterations per compilation | 100,000 |
| Parameters per `fancu` function | 16 |
| Visible functions | 256 |
| Function body expressions | 4,096 |
| Expression depth (including calls) | 64 levels |
| Evaluated function calls per compilation | 65,536 |
| Homogeneous arrays (`cnino liste`) | 128 arrays, max 4,096 elements each |
| Dynamic lists (`cnino porsi`) | Auto-grows up to 4,096 slots |
| Maps (`cnino mapti`) | Up to 4,096 entries |
| Struct definitions (`stura`) | 64 definitions, 32 fields per struct |
| Struct instances (`cnino`) | 128 instances |
| Display draw operations buffer | 256 operations |
| ESP32 UART text output | 64 KiB |
| Delay argument `.delay(ms)` | `0` to `60,000` ms |
| Camera XCLK `.cam .init(xclk_mhz)` | `1` to `20` MHz |

## Specification Sections

- [Basic Syntax and Natural Fragment](Basic-Syntax-and-Natural-Fragment)
- [Boolean Logic and Testing](Boolean-Logic-and-Testing)
- [Lexical Scopes](Lexical-Scopes)
- [Math and Expressions](Math-and-Expressions)
- [Functions and Operator Overloading](Functions-and-Operator-Overloading)
- [Control Flow](Control-Flow)
- [Types and Structs](Types-and-Structs)
- [Packages](Packages)
- [Collections](Collections)
- [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)
- [Input Languages](Input-Languages)
- [Targets and CLI Reference](Targets-and-CLI-Reference)
