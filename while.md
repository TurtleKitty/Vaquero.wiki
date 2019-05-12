## while

This operator is used for looping.
**while** loops until the given predicate expression returns false.
The last value of the while's body expressions becomes the return value of the **while** loop when the predicate returns false.

Syntax: `(while predicate-expr body-expr body-expr ...)`

```scheme
(let (i (cell 0) total (cell 0))
   (while (< i.get 20)
      (total.set! (+ total.get i.get))
      (i.set! i.get.inc)
      (list i.get total.get)))

; (20 190)
```

**next** can be used to skip to the next iteration of the loop.  If the predicate expression returns false at this point, the value sent to **next** is returned as the value of the while form.

```scheme
(let (i (cell 0) total (cell 0))
   (while (< i.get 20)
      (i.set! i.get.inc)
      (when (mod i.get 3)
         (next (list i.get total.get)))
      (total.set! (+ total.get i.get))
      (list i.get total.get)))

; (20 63)
```

**last** can be used to terminate a loop.  The value sent to **last** is returned as the value of the while form.

```scheme
(let (i (cell 0) total (cell 0))
   (while (< i.get 20) 
      (i.set! i.get.inc)
      (when (> total.get 30) 
         (last (list i.get total.get)))
      (total.set! (+ total.get i.get))
      (list i.get total.get)))

; (9 36)
```

