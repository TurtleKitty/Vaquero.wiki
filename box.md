# vector

A **box** is a single mutable cell.

```scheme
(box 3)
   -> #(box 3)

box.val
   -> 3

(box.set! 5)
   -> 5

box.val
   -> 5

```

## messages

**x.type** -> box

**x.val** -> the value inside the box

**(x.set! value)** -> puts a new value in the box

