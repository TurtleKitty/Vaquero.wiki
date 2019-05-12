## cat

Concatenate a bunch of things together into a single [[text|text]].  
**cat** calls to-text on each argument before concatenation.

```scheme
(cat null true " x " 'foo "bar" 'b 'a 'z)
   ; "true x foobarbaz"
```

**cat** accepts an option **with:**, a text that will be used to join the others.

```scheme
(cat null true " x " 'foo "bar" 'b 'a 'z with: "/")
   ; "/true/ x /foo/bar/baz"
```
