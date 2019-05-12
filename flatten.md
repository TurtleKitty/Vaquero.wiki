# flatten

This function flattens lists of lists.

```scheme
(def xs '(1 2 3))
(def ys '(4 5))
(def zs (list xs (list (list ys)))) ; ((1 2 3) (((45))))

(flatten zs)   ; (1 2 3 4 5)
```
