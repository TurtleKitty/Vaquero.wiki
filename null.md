# null

**null** is the absence of value.

## predicate

**(null? x)**

````scheme
(null? null) ; true
(null? ...anything else..) ; false
````

## messages

**null.type** ; (null)

**x.to-bool** ; false

**x.to-text** ; ""

**null** responds to non-universal messages with an error by default.
