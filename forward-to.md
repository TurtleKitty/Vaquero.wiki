## forward-to

This procedure takes an object and returns a procedure that takes a message and forwards it to the object.

```scheme
(def forwarder (forward-to 7))

(forwarder 'inc)  ; 8
(forwarder 'dec)  ; 6
```
