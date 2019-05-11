## promise

This operator allows lazy evaluation of expressions.
It returns a promise which must later be forced by calling the **value** method.
This can be called multiple times; the expression executes but once.

```scheme
(def count (cell 0))

(def p
   (promise
      (seq
         count.inc!
         (* 3 4))))

p.value     ; 12 
count.get   ; 1
p.value     ; 12
p.value     ; 12
count.get   ; 1
```
