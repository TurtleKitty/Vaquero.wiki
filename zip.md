# zip

This function zips lists together.

```scheme
(def xs '(a b c))
(def ys '(1 2 3))
(def zs '(x y z))

(zip xs ys zs)
   -> ((a 1 x) (b 2 y) (c 3 z))

```
