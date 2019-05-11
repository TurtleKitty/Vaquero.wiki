## let

This creates a new environment with new variables.
It's parent environment is the surrounding lexical scope.

```scheme
(let (x 1 y 2)
   (+ x y))    ; 3
```
