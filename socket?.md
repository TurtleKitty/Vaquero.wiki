## socket?

Returns true if the object is a socket.

```scheme
(socket? 2357)    ; false
(socket? 'socket) ; false

(socket? (sys.net.tcp.connect "google.com" 443))
   ; true
```
