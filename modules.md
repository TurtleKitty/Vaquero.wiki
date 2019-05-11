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
; module.vaq

(export strike whomp wallop)

(proc strike (x)
   (cat "Strike " x "!"))

(proc whomp (x)
   (cat "Whomp all over that " x "!"))

(proc wallop (x)
   (list 'WALLOP x))

(proc annihilate (x)
   'ANNIHILATED)
```

```scheme
; toplevel.vaq

#!/usr/local/bin/vaquero run

(proc handler (e k)
   (log (cat "Whoops! " e.message)))

(use my-mod "module.vaq")

(say (my-mod.strike 3))
(say (my-mod.whomp 5))
(say (my-mod.wallop 23))

(guard
   handler
   (say (my-mod.annihilate 23)))

(import my-mod strike whomp)

(say (strike 3))
(say (whomp 5))

(guard
   handler
   (say (wallop 23)))

```

```
; command line

home> ./toplevel.vaq
Strike 3!
Whomp all over that 5!
(WALLOP 23)
"Whoops! This object does not understand how to answer that message."
Strike 3!
Whomp all over that 5!
"Whoops! Name not defined."
```

## github

A special operator allows one to import code from a GitHub repo.
This probably shouldn't be in the core library, but it is for now.

```
(github git-mod turtlekitty/vaquero/tests/modules/proc)

(git-mod.go 1 2) ; '(foreigner 1 2)
```
