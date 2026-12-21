> [Examples Index](Examples) · [Language Specification](Language-Specification)

# Events

## Source (`events.jbo`)

```jbo
# Native typed events (JB-OCC-EVENT-001)
fasnu .temperature .changed sepi .sensor du i32 e .temp du f64.

ca .temperature .changed cpacu .sensor e .temp gasnu
    cusku .temp.
fanmo ca.

mrilu .temperature .changed be 1 e 36.
mrilu .temperature .changed be 2 e 40 denpa.
mrilu .drain.
```

## Run

```sh
jbocc --run examples/events/events.jbo
```

Expected output:

```text
36
40
```
