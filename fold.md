# fold

Generic left-fold function.  Calls to-list on passed objects.

```scheme
(def xs '(1 2 3))
(def ys '(4 5 6))
(def zs #(vector 7 8 9))

(proc zap! (x y z acc)
   (+ x y z acc))

(fold zap! 0 xs ys zs)
   -> 45
```
