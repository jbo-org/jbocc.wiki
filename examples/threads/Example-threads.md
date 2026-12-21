> [Examples Index](Examples) · [Language Specification](Language-Specification)

# Threads & Raw Mailboxes (Unsafe)

## Source (`threads.jbo`)

```jbo
# UNSAFE raw threads and bidirectional mailboxes (JB-OCC-THREAD-002)
# Payloads are raw void* values; no implicit copy or pointee synchronization.
kansa .worker.
lanli .worker.
ciska .worker 10.
ciska .worker 0.
ciska .worker 42.
lanli .worker.
tcidu .worker.
tcidu .worker.
tcidu .worker.
lanli .worker.
penmi .worker.
ganlo .worker.
```

## Run

```sh
jbocc --run examples/threads/threads.jbo
```

Expected output:

```text
false
true
10
0
42
false
```
