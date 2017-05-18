## while

This operator is used for looping.  **while** loops until the given predicate expression returns false.  The last value of the while's body expressions becomes the return value of the **while** loop when the predicate returns false.

```scheme
(let (i (box 0) total (box 0))
   (while (< i.val 20)
      (total.set! (+ total.val i.val))
      (i.set! i.val.inc)
      (list i.val total.val)))

-> (20 190)
```

**next** can be used to skip to the next iteration of the loop.  If the predicate expression returns false at this point, the value sent to **next** is returned as the value of the while form.

```scheme
(let (i (box 0) total (box 0))
   (while (< i.val 20)
      (i.set! i.val.inc)
      (when (mod i.val 3)
         (next (list i.val total.val)))
      (total.set! (+ total.val i.val))
      (list i.val total.val)))

-> (20 63)
```

**last** can be used to terminate a loop.  The value sent to **last** is returned as the value of the while form.

```scheme
(let (i (box 0) total (box 0))
   (while (< i.val 20) 
      (i.set! i.val.inc)
      (when (> total.val 30) 
         (last (list i.val total.val)))
      (total.set! (+ total.val i.val))
      (list i.val total.val)))

-> (9 36)
```

