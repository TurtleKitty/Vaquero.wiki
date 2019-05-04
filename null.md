# null

**null** is the absence of value.

## predicate

**(null? x)**

````scheme
(null? null) ; true
(null? ...anything else..) ; false
````

## messages

**null.type**

````scheme
(null)
````

**null.to-bool**

````scheme
false
````

**null.to-text**

````scheme
""
````

**null** responds to non-universal messages with an error by default.
