# Coroutines

Coroutines in Corvin are essentially treated as arrays of indeterminate length. Coroutines cache their results as they yield them, increasing speed for a sacrifice in memory.

Coroutines cannot be declared directly, but instead, any function that uses the `yield` keyword returns a coroutine once fully applied. The function is simply in charge of gathering the arguments for the coroutine.

Accessing a coroutine works in the same way as accessing an array. Ranges can also be provided:

```JavaScript
    Function<Coroutine<Int>> incrementFromN = (Int i) => { yield i++; };
    Coroutine<Int> a = incrementFromN(5);
    Coroutine<Int> b = incrementFromN(100);
    a[5] //> 10
    b[1] //> 101
    b[10..15] //> [10, 11, 12, 13, 14]
```

## Interaction with mutability

TODO