# Math and Expressions

`jbocc` supports compile-time numeric, bitwise, comparison, and Boolean expressions. All inputs are known at compile time and folded into precomputed output with no runtime math interpreter. See [Example-math](Example-math).

## Usage

Write one expression per sentence:

- Top-level assignments (`x = 10.`) store a value silently.
- Other expressions (including calls and `++`/`--` updates) print their result **only when the global `EVAL` flag is true** (`--run`). When compiling (`-S`, `-c`, `--wasm`, or linking), `EVAL` is false and output requires an explicit `cusku` / `print` statement.
- The optional prefix `math` explicitly selects the expression parser.
- Use parentheses `(...)` to group operands.

```text
x = 6.
y = 7.
x * y.
# 42
```

## Operator Precedence

Listed from highest to lowest precedence:

| Operators | Meaning |
|---|---|
| `.name(...)`, `x++`, `x--` | Function call, postfix increment/decrement (yields old value) |
| `**` | Power (right-associative) |
| `+x`, `-x`, `!`, `not`, `~`, `++x`, `--x` | Unary sign, logical NOT, bitwise complement, prefix update (yields new value) |
| `*`, `/`, `//`, `%` | Multiply, divide, floor divide, modulo with divisor sign |
| `+`, `-` | Add, subtract |
| `<<`, `>>` | Left shift, arithmetic right shift |
| `==`, `!=`, `<`, `<=`, `>`, `>=` | Comparisons |
| `&` | Bitwise AND |
| `^` | Bitwise XOR |
| `\|` | Bitwise OR |
| `&&`, `and`, `!&`, `nand` | Logical AND, NAND |
| `^^`, `xor`, `!^`, `xnor` | Logical XOR, XNOR |
| `\|\|`, `or`, `!\|`, `nor` | Logical OR, NOR |
| `=>`, `implies` | Implication (right-associative) |
| `<=>`, `iff` | Equivalence |
| `=`, `+=`, `-=`, `*=`, `/=`, `//=`, `%=`, `**=` | Assignment and arithmetic compound updates (right-associative) |
| `&=`, `^=`, `\|=`, `<<=`, `>>=`, `&&=`, `^^=`, `\|\|=` | Bitwise and logical compound updates (same precedence as assignment) |

## Examples & Edge Cases

- `-2 ** 2` evaluates to `-4`.
- `2 ** -3` evaluates to `0.125`.
- `-7 // 3` evaluates to `-3`.
- `-7 % 3` evaluates to `2`.
- Only `=` can introduce a new variable; compound assignments require an existing binding.

## Truth-Value Semantics

Boolean results print as `true` or `false`. Numeric values are coerced in Boolean contexts as:

- `> 0` → `true`
- `<= 0` → `false`

Accepted truth-value literal words:

- **True**: `true`, `yes`, `positive`, `go'i`, `ja'a`, `je'a`, `jetnu`
- **False**: `false`, `no`, `negative`, `jitfa`, `na'e`, `to'e`, `no'e`

**Short-circuiting**: `&&`/`and`, `||`/`or`, `!&`/`nand`, `!|`/`nor`, and `=>`/`implies` skip evaluating the right operand when the left determines the result. Skipped expressions are still parsed for syntax errors.

## Number Representation & Error Rules

- Numbers use C double precision (`f64`) by default. See [Types and Structs](Types-and-Structs) for fixed-width typed variables.
- Equality (`==`, `!=`) compares numeric values directly.
- Bitwise operations convert operands to signed 32-bit integers; shift counts must be in `0..31`.
- Division by zero, non-finite results (`NaN`, `Inf`), invalid powers, and out-of-range shifts are compile-time errors.
- Nesting limit: **64** expression levels (including function calls).
