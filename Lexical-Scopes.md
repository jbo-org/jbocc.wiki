# Lexical Scopes

`jbocc` supports lexical blocks using standalone `tu'e` (open) and `tu'u` (close) statements. Indentation is optional. See [Example-scope](Example-scope).

## Syntax

```text
mi citka ti
tu'e
    mi citka ta
    tu'e
        mi citka tu
        mi citka ma
    tu'u
    mi citka ma
tu'u
mi citka ma
```

Output:

```text
ma = ti, ta, tu
ma = ti, ta
ma = ti
```

## Scoping Rules

- **Nesting**: Up to **64** nested `tu'e` / `tu'u` blocks are allowed. Unmatched `tu'u` or unclosed `tu'e` is a compile error.
- **Facts**: Each block sees all assertions from its enclosing contexts. On exit (`tu'u`), only facts newly introduced in that block are dropped; inherited facts are preserved even if re-asserted inside the block.
- **Negative facts**: Explicitly negative facts (`na`) remain independent of positive ones in every scope.
- **Sibling isolation**: Sibling blocks cannot see each other's local additions.
- **Math bindings and functions**: Variable bindings and `fancu` function definitions also follow `tu'e` / `tu'u` scope boundaries. Updating an inherited variable inside a block creates a local copy, leaving the enclosing value unchanged after `tu'u`.
- **Queries & printing**: Queries (`xu`, `ma`) and `test` directives evaluate against the current scope. `mi cusku lu ... li'u` print instructions emit immediately.
- **Period-delimited mode**: End scope markers with periods (`tu'e. ... tu'u.`).
