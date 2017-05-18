## for

This operator is used for looping.
The syntax is (for init-list predicate-expr update-expr body-expr body-expr ...).

```scheme
(for (i (box 0) total (box 0)) (<= i.val 20) (i.set! i.val.inc)
    (total.set! (+ total.val i.val))
    total.val)

-> 210
```

**next** will skip to the next iteration of the loop.

```scheme
(for (i (box 0) total (box 0)) (<= i.val 20) (i.set! i.val.inc)
    (when (mod i.val 2)
        (next total.val))
    (total.set! (+ total.val i.val))
    total.val)

-> 110
```

**redo** restarts a loop iteration without running the update expression.

```scheme
(for (i (box 0) total (box 0)) (<= i.val 20) (i.set! i.val.inc)
    (when (mod total.val 2)
        (total.set! total.val.inc)
        (redo total.val))
    (total.set! (+ total.val i.val))
    total.val)

-> 220
```

**last** terminates a loop.

```scheme
(for (i (box 0) total (box 0)) (<= i.val 20) (i.set! i.val.inc)
    (when (> total.val 100)
        (last total.val))
    (total.set! (+ total.val i.val))
    total.val)

-> 105
```

