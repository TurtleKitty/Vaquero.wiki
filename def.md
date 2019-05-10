## def

Bind a name (represented by an unquoted symbol) to a value.

```scheme
(def x 5)                        ; 5
(def square (proc (v) (* v v)))  ; (proc (v) ...)
(square x)                       ; 25
```
