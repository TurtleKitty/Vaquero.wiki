## thunk

Syntactic sugar for (lambda () ...).  It creates a function of no arguments from the expressions.

```scheme
(def x (cell 0))

(def incrementer
   (thunk
      x.inc!
      (say x.get)))

(incrementer)  ; 1
(incrementer)  ; 2
(incrementer)  ; 3
```
