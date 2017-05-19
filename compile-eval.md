## compile-eval

This allows the programmer to define variables and procedures for use by operators during compile time.  The things so defined will disappear before runtime.

```scheme

(def foo 1)
(proc bar (x) (+ x 10))

(op baz ()
   (... foo or bar ...))
   -> ERROR

(compile-eval
   (def foo 1)
   (proc bar (x) (+ x 10)))

(op baz ()
   (... foo or bar ...)) -> Ok!
```
