# null

**null** is the absence of value.

## predicate

**(null? x)**

````scheme
(null? null)  ; true
(null? 0)     ; false
(null? "")    ; false
(null? false) ; false
````

## messages

````scheme
null.type    ; (null)
null.to-bool ; false
null.to-text ; ""
````

