## env

This dynamic variable is a pointer to the current lexical [[environment|environment]].

```scheme
(let (x 1 y 2) env)
    -> #(env x 1 y 2)
```
