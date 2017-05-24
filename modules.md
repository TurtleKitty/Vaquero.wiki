# Module system

## use

The use operator takes a name and path.  It pulls in code from another place, either a file or URI.
It evaluates the module in its own environment and continuation, then assigns any exports to a module object.


## import

The import operator takes the name of a previously defined module and a list of names.
It then imports those names into the current environment.
It works at compile-time, so can be used to import operators as well as runtime objects.


## export

The export operator takes a set of names.  Only these names will be returned to programs that use the module.
All other names are private to the module.


```scheme
; toplevel.vaq

#!/usr/local/bin/vaquero run

(use my-mod "module.vaq")

(import my-mod strike whomp)

(say (strike 3))
(say (whomp 5))
(say (my-mod.wallop 23))

```

```scheme
; module.vaq

(export strike whomp wallop)

(proc strike (x)
   (cat "Strike " x "!"))

(proc whomp (x)
   (cat "Whomp all over that " x "!"))

(proc wallop (x)
   (list 'WALLOP x))
```

```
; command line

home> ./toplevel.vaq
Strike 3!
Whomp all over that 5!
(WALLOP 23)
```
