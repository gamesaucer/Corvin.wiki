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

## `do` keyword

When writing a loop that needs to be run at least once, there is the `do` keyword which allows you to defer checking the condition until the end of the loop. However, this can be leveraged for making a loop where there *is* no condition, such as might be the case for a coroutine:

```JavaScript
Int[] squares = (Int x = 0 => do yield x++ => x**2)[1..101];
```

The expression `Int x = 0 => do yield x++ => x**2` is of type `Function<Coroutine<Function<Int>>>`. Since the wrapping function is already fully applied, using it in a place where a function type isn't required automatically carries it out, giving rise to an expression of type `Coroutine<Function<Int>>`. Using a range operator gives us a type of `Array<Function<Int>>`, but once again, as the function is already fully applied, this becomes an `Array<Int>` and thus gives us the final value--the squares of the numbers 1 through 100.

Of course, this specific example is better implemented without coroutines:

```JavaScript
Int[] squares = for (Int x : 1..101) { x**2 };
```

## Interaction with mutability

Since a coroutine can only be indirectly created using a function, and parameters are by default immutable, the arguments of any coroutine are automatically immutable, even if the arguments passed into the function were mutable.

This is to say, there's no such thing as an impure coroutine in Corvin.