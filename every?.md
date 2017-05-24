## every?

Test whether every member of a list satisfieds the passed predicate.

```scheme

(proc is-1 (x)
   (= x 1))

(any? is-1 '(1 1 1))
   -> true

(any? is-1 '(0 1 0))
   -> false

(any? is-1 '(2 3 5))
   -> false

```
