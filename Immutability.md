# Immutability

Most variables in Corvin you will work with will be immutable. This is not a restriction in any way, but simply an attempt to keep things clean and reduce unexpected side effects.

You can reassign an immutable variable, however, any other functions using that variable, even by reference, will not see the change. You're essentially declaring a new variable with an identical name and type.

If you wish for an object to be mutable, there are two ways of doing so. The first is to declare the value mutable using the `Mutable<T>` type. The other is to make functions with side effects return the affected objects. Just like a function such as `Math.sqrt(n)` in a language like JS doesn't modify `n`, a function like `o.setName n` in Corvin will not, by default, modify o. You need to reassign it to the variable, like so: `o = o.setName n`. The function body of `setName` will look something like this: `this.name = n this`. The last expression in the function, `this`, will be returned. By assigning it to `o` again, the change is preserved.

Remember that functions can have multiple return values. So this is perfectly possible: `(value, o) = o.getterWithSideEffects()`. Best practice would be for all functions with side effects to use their final return value to return the object. This way the value in question can be easily left out in case the instance is `Mutable` and the reassignment doesn't need to take place.

## `Mutable<T>`

The Mutable type represents functionality internal to the Corvin language. The reason this approach was chosen rather than for example `mut int i` is that by making Mutable an explicit part of the type, it can be checked against, and the programmer will be more conscious of its mutable status. This also serves to discourage the use of mutable variables in cases where this is not necessary (in many cases people use `let` or `var` in JS when `const` would suffice; in Corvin the easiest way to declare a variable is to make it immutable, so only variables that need to be mutable, will be.)