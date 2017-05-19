## each

This operator is used to iterate over data structures.

```scheme
(let (items (range 1 5) total (box 0))
   (each n items
      (total.set! (+ total.val n)))
   total.val)

-> 15

(let (items (apply vector (range 1 5) (:)) total (box 0))
   (each n items
      (total.set! (+ total.val n)))
   total.val)

-> 15

(let (items (: x 1 y 2 z 3 u 4 v 5) total (box 0))
   (each n items
      (total.set! (+ total.val n.val)))
   total.val)

-> 15
```
