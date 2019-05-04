# bool

A **bool** is either **true** or **false**.

## predicate

**(bool? x)**

```scheme
(bool? true)   ; true
(bool? false)  ; true
(bool? null)   ; false
(bool? "true") ; false
(bool? 0)      ; false
```

## messages

```scheme
true.type     ; (bool)
false.type    ; (bool)
true.to-text  ; "true"
false.to-text ; "false"
true.not      ; false
false.not     ; true
```
