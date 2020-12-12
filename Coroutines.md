# Coroutines

Coroutines in Corvin are essentially treated as arrays of indeterminate length. Coroutines cache their results as they yield them, sacrificing memory for an increase in speed.

Coroutines cannot be declared directly, but instead, any function that uses the `yield` keyword returns a coroutine once fully applied. The function is simply in charge of gathering the arguments for the coroutine.

Accessing a coroutine works in the same way as accessing an array. Ranges can also be provided:

```JavaScript
Function<Coroutine<Int>> incrementFromN = (Int i) => { while(true) { yield i++; }; };
Coroutine<Int> a = incrementFromN(5);
Coroutine<Int> b = incrementFromN(100);
a[5] //> 10
b[1] //> 101
b[10..15] //> [10, 11, 12, 13, 14]
```

## Interaction with mutability

Since a coroutine can only be indirectly created using a function, and parameters are by default immutable, the arguments of any coroutine are automatically immutable, even if the arguments passed into the function were mutable.

This is to say, there's no such thing as an impure coroutine in Corvin.