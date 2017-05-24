## bind

Bind multiple names with an expression that returns a list.

```scheme
(bind (a b c)
   (list 2 3 (+ 2 3)))

(and (= a 2) (= b 3) (= c 5))
   -> true
```

