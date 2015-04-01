## Convenience methods
A very common pattern in smalltalk

### Intent
Make complex messages easier to send by providing [nested](http://en.wikipedia.org/wiki/Matryoshka_doll) degenerate methods which each supply more default values for the arguments.

### Implementation
```
doSomething: arg1
  ^ self doSomething: arg1 ifA: arg2Default

doSomething: arg1 ifA: arg2
  ^ self doSomething: arg1 ifA: arg2 ifB: arg3Default
```

### Consequences
1. Complex messages are made easier to set up
2. Argument defaults are made explicit
3. The object becomes harder to understand as it's interface explodes