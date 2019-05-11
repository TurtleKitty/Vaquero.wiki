## return

This dynamic variable terminates a procedure and returns the value given.
As procedures return their final expression's value by default, this operator is only necessary for early termination.

```scheme
(proc foo (x)
   (when (= x 0)
      (return 42))
   (* x 7))

(foo 0) ; 42
(foo 2) ; 14
```
