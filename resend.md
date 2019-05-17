## resend

This function takes a message name and returns a function that takes an object and applies that message to it.

```scheme
(def xs (list 1 2 3))
(map (resend 'inc) xs) ; (list 2 3 4)
```
