# Control Flow

`jbocc` supports compile-time conditionals and loops following the `... gasnu ... fanmo <keyword>` block convention. All control flow works uniformly across `--run`, `--emit`, WebAssembly, and all 78 native/embedded targets.

## Conditionals (`if`)

See [Example-if](Example-if).

- `ganai <condition> gi` — start conditional (**if** `<condition>` **then**)
- `fanmo ganai` — close conditional (**end if**)

```text
x = 10.
ganai x > 5 gi
    mi cusku lu x is greater than five li'u.
fanmo ganai.
```

- Conditions are evaluated with `eval_cond()` (`> 0` is true, `<= 0` is false; Lojban truth-value words are accepted; assignments are disallowed inside the condition).
- Statements inside a false branch are skipped at compile time.
- Up to **64** nested `ganai` blocks are supported.

## While Loops (`while`)

See [Example-while](Example-while).

- `cabna <condition> gasnu` — start loop (**while** `<condition>` **do**)
- `fanmo cabna` — close loop (**end while**)

```text
i = 1.
sum = 0.
cabna i <= 5 gasnu
    sum += i.
    i += 1.
fanmo cabna.
sum.
```

The condition is re-evaluated before each iteration with `eval_cond()`.

## For Loops (`for`)

See [Example-for](Example-for).

- `ro <init>; <condition>; <step> gasnu` — start loop (**for** `<init>; <condition>; <step>` **do**)
- `fanmo ro` — close loop (**end for**)

```text
sum = 0.
ro i = 1; i <= 5; i += 1 gasnu
    sum += i.
fanmo ro.
sum.
```

- `<init>` may be an assignment (`i = 1`) or a bare iterator name (`i`, initialized to `0` if undefined or keeping its existing value).
- `<init>`, `<condition>`, and `<step>` must all be non-empty.

### For-Each Loops (`for ... in`)

Iterate directly over an array inside a function body using `vi` (`in` in `-il en`):

```text
for .current .tree in .forest do
    .cut .planks is .cut .tree(.current .tree).
    do .extend(.cut .planks) to .planks.
end for.
```

Lojban form: `ro .elem vi .arr gasnu ... fanmo ro.`.

## Do-While Loops (`do-while`)

See [Example-do-while](Example-do-while).

- `gasnu` — start loop (**do**)
- `cabna <condition>` — loop condition (**while** `<condition>`)
- `fanmo gasnu` — close loop (**end do**)

```text
i = 1.
gasnu
    i.
    i += 1.
cabna i <= 3.
fanmo gasnu.
```

The body always executes **at least once** before `<condition>` is evaluated with `eval_cond()`.

## Loop Limits

All three loop forms (`cabna`, `ro`, `gasnu`) share the same limits:

| Limit | Value |
|---|---|
| Maximum nesting depth | 16 levels |
| Maximum body size | 256 statements |
| Maximum total iterations per compilation | 100,000 |

For infinite bare-metal hardware loops on microcontrollers, see `rapli ... fanmo rapli` in [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins).
