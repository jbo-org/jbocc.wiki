# Welcome to the jbocc Wiki

**jbocc** is a compiler for a small subset of [Lojban](https://www.lojban.org/) extended with compile-time math, typed functions, structs, collections, operator overloading, and bare-metal hardware built-ins. It compiles to native assembly, WebAssembly, or bare-metal firmware across **78 build targets** without generating C.

## Quick Example

```text
fancu .area .of .rectangle(width, height) namcu gasnu
    xruti width * height.
fanmo fancu.

.area .of .rectangle(6, 7).
```

```sh
jbocc --run --eval "mi citka ti .i mi citka ma"
# ma = ti
```

## Language Specification

- [Language Specification Overview](Language-Specification) — compilation model, sentence separation, lexical rules, and limits
- [Basic Syntax and Natural Fragment](Basic-Syntax-and-Natural-Fragment) — bridi, sumti, selbri, cmavo (`SE`, `NAhE`, `NA`), tanru, `be`/`be'o`, `xu`/`ma`, and quoted printing
- [Boolean Logic and Testing](Boolean-Logic-and-Testing) — prefix `test` expressions (`na`, `je`, `ja`)
- [Lexical Scopes](Lexical-Scopes) — `tu'e` / `tu'u` blocks for facts, math bindings, and functions
- [Math and Expressions](Math-and-Expressions) — operators, precedence, associativity, short-circuit logic, and truth-value literals
- [Functions and Operator Overloading](Functions-and-Operator-Overloading) — dotted names, `fancu`, `xruti`, closures, and `pamei` overloads
- [Control Flow](Control-Flow) — `ganai` (`if`), `cabna` (`while`), `ro` (`for`), and `gasnu ... cabna` (`do-while`)
- [Types and Structs](Types-and-Structs) — fixed-width numeric types (`i8..u64`, `f32`, `f64`), `stura`, and `vasru` composition
- [Packages](Packages) — `girzu` namespaces, `girzu .` global reset, and `pilno` imports
- [Collections](Collections) — arrays (`cnino liste`), lists (`cnino porsi`), and maps (`cnino mapti`)
- [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins) — GPIO, delay, `rapli`, display, camera, LED matrix, RF, LoRa, servo/motor, and pin rules
- [Input Languages](Input-Languages) — `-il` / `--input-language`, JSON Schema, `en` built-in, and custom token files
- [Targets and CLI Reference](Targets-and-CLI-Reference) — all 78 targets, flags, toolchains, cross-compilation, and WebAssembly

## Examples

- [All Examples Index](Examples) — wiki pages for all **108 examples** (language features, peripheral demos, and all 78 target boards)
  - Start with: [example](Example-example), [natural](Example-natural), [print](Example-print), [logic](Example-logic), [scope](Example-scope), [math](Example-math), [functions](Example-functions)
  - Control flow & types: [if](Example-if), [while](Example-while), [for](Example-for), [do-while](Example-do-while), [array](Example-array), [list](Example-list), [map](Example-map), [overloading](Example-overloading), [struct](Example-struct), [methods](Example-methods), [package](Example-package), [types](Example-types), [english](Example-english)
  - Hardware highlights: [blink](Example-blink), [display](Example-display), [cam](Example-cam), [cam-ov3660](Example-cam-ov3660), [uno-r4-matrix](Example-uno-r4-matrix), [sdr-ad9363](Example-sdr-ad9363), [heltec-lora-v4](Example-heltec-lora-v4), [wukong](Example-wukong)
