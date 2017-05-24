# map

Generic mapping function.  Calls to-list on passed objects.

```scheme
(def xs '(1 2 3))
(def ys '(4 5 6))
(def zs #(vector 7 8 9))

(proc bam! (x y z)
   (* (+ x y) z))

(map bam! xs ys zs)
   -> (35 56 81)
```
 
