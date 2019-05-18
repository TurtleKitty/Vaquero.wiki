## apply?

Returns true if the object in question answers the message **apply**.

```scheme
(apply? +)        ; true
(apply? append)   ; true
(apply? map)      ; true
(apply? (cell 1)  ; false
(apply? 'foo)     ; false
```
