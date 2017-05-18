## wall

This operator delimits lexical scope.  It creates a new environment sealed off from its parent, thus sandboxing code beneath it.

```scheme
(def x 1)
(def y 2)
(def z 3)

(wall (x 2 y (+ y 1))
   (+ x y))

   -> 5

(wall (x 1 y 2)
   z)

   z -> ERROR z is not defined
```
