## apply

Applies an object to a list of arguments and a record of options. The object in question must answer the message **apply**

```scheme
(apply + '(1 2 3 4 5) (:))
    -> 15

(+.apply '(1 2 3 4 5) null)
    -> 15
```
