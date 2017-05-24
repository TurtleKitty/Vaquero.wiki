## seal

This procedure make objects immutable.

The programmer can instruct **seal** to pass along messages with the **pass:** keyword.  
and to hide other messages with the **hide:** keyword.  
The **secret:** option allows the sealed object to be unsealed at a later time.  


```scheme
(def r (: x 1 y 2))
(def sr (seal r pass: '(x y)))
(def hr (seal r hide: '(set! del!)))
(def xr (seal r pass: '() secret: 'foonballardy)) ; You know nothing about me!
(proc handler (e k) true)

sr.type
   -> 'sealed-object

(list sr.x sr.y)
   -> (1 2)

(hr.get 'x)
   -> 2

(xr.get 'x)
   -> ERROR

(sr.unseal 'wrong)
   -> ERROR

(def free (xr.unseal 'foonballardy))

(free.get 'x)
   -> 2


         (and (= sr.x 1) (= sr.y 2))
         (guard
            handler
            (hr.set! 0 2)
            false)
         (guard
            handler
            (xr.get 'x)
            false)
         (seq
            (r.set! 'x 2)
            true)
         (= sr.x 2)
         (= (hr.get 'x) 2)
         (guard
            handler
            (sr.unseal 'wrong)
            false)
         (send (xr.unseal 'foonballardy) 'x))))
```

