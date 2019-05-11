## or?

This procedure tests boolean disjunction.
It differs from [[or|or]] in that it evaluates all its arguments and can be passed to higher-order functions. 

```scheme
(or? 1 2)      ; 1
(or? 0 0 3)    ; 3
(or? 0 "" ())  ; false
```
