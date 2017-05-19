## thunk

Syntactic sugar for (lambda () ...).  It creates a function of no arguments from the expressions.

```scheme
(def x (box 0))

(def incrementer
    (thunk
        (x.set! x.inc)
        (say x)))

(incrementer)
1
(incrementer)
2
(incrementer)
3
```
