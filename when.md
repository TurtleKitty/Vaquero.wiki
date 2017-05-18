## when

This operator is a one-armed version of if. It is most useful for side effects.

```scheme
(def some-variable (box null))

(proc foo (x)
   (when x
      (some-variable.set! true)
      (say "Yay!")))

(foo 0)  ; no output
   -> null

some-variable.val
   -> null

(foo 1)  ; Yay!
   -> null

some-variable.val -> true
```


