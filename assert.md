## assert

This operator tests a predicate and throws an error if it returns false. 

```scheme
(def x 1)

(assert (+ x 1)) ; true
(assert (- x 1)) ; (runtime-error (assertion-failed (- x 1) "(assert ...) FAIL"))
```
