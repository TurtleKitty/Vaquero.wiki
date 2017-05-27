# env

Environments map names to values.  
Whenever you bind a name (def name value), you are changing the environment.  
Functions and operators close over the variables in their lexical parent environments.
Environments are append-only.

The current environment can be accessed with the operator **env**.

## messages

**(x.get name)**, **(x.has? name)**, **x.to-bool**, **x.pairs** -> see [[record|record]].

**x.type** -> env

**x.parent** -> returns the environment's parent.

**(x.def! name value)** -> bind a new name to a value in the environment

**(x.lookup name)** -> looks up a name in the current environment.  If not found, lookup searches all mama environments recursively.

**(x.extend names values)** -> creates a new environment, with x as mama, and binds the list of names to their respective values.

**(x.eval S-expression)** -> evaluates the expression in the environment x

**(x.expand S-expression)** -> macroexpands the given expression in the environment x

**(x.load stream)** -> reads a sequence of objects from a stream and evaluates the sequence in the environment x
