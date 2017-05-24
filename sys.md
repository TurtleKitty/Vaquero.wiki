## sys

This object is magic.  It exists only at the top level of the program.

**sys.opt**
This contains a table of command line options prefixed by **-** or **--**.

**sys.rest**
This contains a list of command line options not prefixed by dashes.

```scheme

; cli.vaq
#!/usr/local/bin/vaquero run
(say (list sys.opt sys.rest))

; command line

home> ./cli.vaq foo bar baz -x 2 -y 3 --foonballardy 42
(#(table x 2 y 3 foonballardy 42) (foo bar baz))

```

**sys.time**  **sys.ts**  
Time functions.

```scheme
(sys.time)
    -> 1439167942

sys.ts
    -> 1439167942
```

**(sys.srand n)**

Seed the pseudorandom number generator with the value **n**.

```scheme
(sys.srand 99999)
    -> null

(ndx 10 6)
    -> 31

(ndx 10 6)
    -> 41

(ndx 10 6)
    -> 34

(sys.srand 99999)
    -> null

(ndx 10 6)
    -> 31

(ndx 10 6)
    -> 41

(ndx 10 6)
    -> 34
```

## sub-objects

**sys** contains sub-objects with specific purposes:

**[[sys.env|sys.env]]** contains environment variables from outside the program.  
**[[sys.fs|sys.fs]]** is the interface to the file system.  
**[[sys.proc|sys.proc]]** controls processes.  
**[[sys.net|sys.net]]** allows network access.  
**[[sys.signal|sys.signal]]** lets one send and receive *nix signals.  

### Note

Aside from stdout, stdin, and stderr, all operating system interfaces are contained within **sys**. If an imported module wants to open files, fork processes, or talk to the network, it has to be passed this capability from the top-level program.  This gives Vaquero some degree of object capability security; untrusted code can be run in a sandboxed environment.

```scheme

; foo.vaq

#!/usr/local/bin/vaquero run

(use bar "bar.vaq")

(def my-bar (bar.create sys.proc))

(my-bar)
```

```scheme
; bar.vaq

(export create)

(proc create (sys-proc)
   (proc ()
      (proc f ()
         (proc go (n)
            (say n)
            (sys-proc.sleep (ndx 2 6)))
         (go 1)
         (go 2)
         (go 3)
         (say "Gone!")
         (sys-proc.exit))
      (each n (range 1 5)
         (sys-proc.fork f))
      null))
```

```
; command line

home> ./foo.vaq 
1
1
1
1
1
home> 2
3
2
2
Gone!
2
2
3
3
3
Gone!
3
Gone!
Gone!
Gone!

```

