# Basic Syntax and Natural Fragment

`jbocc` models a closed-world fact base of binary predicates over five concrete symbols. See [Example-example](Example-example), [Example-natural](Example-natural), and [Example-print](Example-print).

## Core Vocabulary

### Arguments (sumti)

| Word | Meaning |
|---|---|
| `mi` | me / I |
| `do` | you |
| `ti` | this (pointed-out thing) |
| `ta` | that (nearby pointed-out thing) |
| `tu` | yonder (distant pointed-out thing) |
| `ma` | query placeholder ("what/who?") |

### Predicates (brivla / gismu)

| Word | Meaning |
|---|---|
| `prami` | loves |
| `pendo` | is a friend of |
| `nelci` | likes |
| `citka` | eats |
| `dunda` | gives |
| `zvati` | is at / located at |
| `ponse` | possesses / owns |
| `djuno` | knows |
| `zgana` | observes / senses |
| `tavla` | speaks to |

`include/brivla.h` defines the ten implemented roots and three word classes (`GISMU`, `LUJVO`, `FUHIVLA`). `include/gismu.h` lists all 1,342 official five-letter headwords for diagnostic purposes only.

### Grammatical Families (cmavo)

Defined in `include/cmavo.h`:

| Family | Members and meaning | Implementation |
|---|---|---|
| **SE** | `se`, `te`, `ve`, `xe` exchange x1 with x2, x3, x4, x5 respectively | All four execute (`se` swaps x1/x2; `te`/`ve`/`xe` occupy independent conversion planes). |
| **NAhE** | `je'a` affirms, `na'e` means other than, `no'e` marks a neutral midpoint, `to'e` marks the opposite | All four execute as independent scalar slots (distinct from Boolean `na`). |
| **NA** | `na` negates a bridi, `ja'a` affirms it | Explicitly negative facts are stored separately. No consistency checking or inference. |

## Basic Syntax

```text
line      = [xu] argument predicate argument
argument  = mi | do | ti | ta | tu | ma
predicate = prami | pendo | nelci | citka
```

- Assertions store a fact in the current scope.
- Prefix `xu` asks a yes/no question, printing `yes` or `unknown`.
- Replacing either argument with `ma` performs a lookup, printing `ma = <matches>` in argument order (`mi`, `do`, `ti`, `ta`, `tu`) or `unknown`.
- Only one `ma` is permitted per query, and `ma` cannot be combined with `xu`.
- Questions see only facts asserted earlier in the same run.
- Duplicate facts collapse; there is no inference, automatic symmetry, or omitted-place filling.

## Natural Fragment

```text
sentence = [xu] argument [na | ja'a] selbri [be] argument
selbri   = [je'a] [se] predicate | predicate predicate
```

- Sentences can be separated by `.` or whitespace-delimited `.i`.
- A linked second argument introduced with `be` may optionally end with `be'o`.
- No internal links on a modifier, `bei` chains, or nested tanru.
- Each ordered pair of predicates (`predicate predicate`) forms a distinct opaque binary relation (tanru). Asserting `mi nelci pendo do` does **not** assert `mi pendo do`.
- Positive and negative facts coexist independently across 40 relation identifiers (4 simple + 16 compound, each with 2 polarities).
- Only explicit matching evidence produces `yes`, even for a negative question.

## Quoted Printing

`jbocc` supports two forms of explicit printing:

1. **Standalone `cusku` / `print`** *(v0.7.0+ / v0.7.1)*: accepts **only** a quoted string (`"..."` or `lu ... li'u`) or a `.lerfu` string variable (e.g. `cusku msg.` / `print msg.`). Original case inside `"..."` is preserved. Bare unquoted words that are not `.lerfu` variables fail with a compile error rather than printing literally.
2. **Legacy `mi cusku lu <words> li'u`** (quote data, asserts no facts):
   - **Default mode**: normalizes case and spacing; accepts 1–11 words of letters and apostrophes, up to 127 characters, without nested quotes or sentence separators.
   - **English mode (`--english` / `-e`)**: translates supported 3-word quotes at compile time:
     - Subject: `mi` (`I`) or `do` (`you`)
     - Predicate: `prami`, `pendo`, `nelci`, or `citka`
     - Object: `mi`, `do`, or `ti`
     - Example: `mi cusku lu mi citka ti li'u` → `I eat this.`
     - Other translations produce a line-numbered compile error.
     - `--english` affects only print instructions.

```sh
jbocc --run -e --eval "mi cusku lu mi citka ti li'u"
# I eat this.
```
