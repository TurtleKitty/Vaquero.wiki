## parse

This function is shorthand for text.to-stream.read-seq.

```scheme
(parse "(def x 1) (def id (uuid)) (say x id)")
    ; (seq (def x 1) (def id (uuid)) (say x id))
```
