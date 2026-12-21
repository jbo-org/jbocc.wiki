# Boolean Logic and Testing

`jbocc` includes a **custom prefix Boolean language** for querying asserted facts with the `test` directive. This is a compiler convention, not standard Lojban grammar. See [Example-logic](Example-logic).

## Example

```text
mi prami do
test je (mi prami do) (na (do prami mi))
test ja false (mi prami do)
test na true
```

Output:

```text
true
true
false
```

## Grammar

```text
statement = "test" expr
expr      = "true" | "false"
          | "na" expr
          | "je" expr expr
          | "ja" expr expr
          | "(" expr ")"
          | concrete predicate concrete
concrete  = mi | do | ti | ta | tu
```

## Operators

| Operator | Meaning |
|---|---|
| `true` / `false` | Boolean literals |
| `na expr` | Logical NOT |
| `je expr expr` | Logical AND |
| `ja expr expr` | Logical inclusive OR |
| `( expr )` | Grouping |

## Semantics & Limits

- Tests check **membership in the facts asserted so far**.
- An absent fact evaluates to **`false`** inside `test`, whereas a standalone `xu` query prints **`unknown`**. Absence does not imply real-world falsity.
- Results are folded during compilation/assembly generation and print `true` or `false` on their own line.
- Supported in `--run`, native assembly/executables, and WebAssembly (`--wasm`).
- **Not supported** with `--emit`.
- No variable binding, rule inference, or persistent storage inside prefix `test` expressions.
- Limits: **64** expression levels (including parentheses) and **65,536** expression nodes across the file.
