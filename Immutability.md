# Immutability

Most variables in Corvin you will work with will be immutable. This is not a restriction in any way, but simply an attempt to keep things clean and reduce unexpected side effects.

You can reassign an immutable variable, however, any other functions using that variable, even by reference, will not see the change. You're essentially declaring a new variable with an identical name and type.

If you wish for an object to be mutable, there are two ways of doing so. The first is to declare the value mutable using the `Mutable<T>` type. The other is to make functions with side effects return the affected objects. Just like a function such as `Math.sqrt(n)` in a language like JS doesn't modify `n`, a function like `o.setName n` in Corvin will not, by default, modify o. You need to reassign it to the variable, like so: `o = o.setName n`. The function body of `setName` will look something like this: `this.name = n this`. The last expression in the function, `this`, will be returned. By assigning it to `o` again, the change is preserved.

Remember that functions can have multiple return values. So this is perfectly possible: `(value, o) = o.getterWithSideEffects()`. Best practice would be for all functions with side effects to use their final return value to return the object. This way the value in question can be easily left out in case the instance is `Mutable` and the reassignment doesn't need to take place.

## `Mutable<T>`

The Mutable type represents functionality internal to the Corvin language. The reason this approach was chosen rather than for example `mut int i` is that by making Mutable an explicit part of the type, it can be checked against, and the programmer will be more conscious of its mutable status. This also serves to discourage the use of mutable variables in cases where this is not necessary (in many cases people use `let` or `var` in JS when `const` would suffice; in Corvin the easiest way to declare a variable is to make it immutable, so only variables that need to be mutable, will be.)

## Propagation of mutable variables

functions that don't explicitly accept mutable variables will default to treating the variable provided as immutable internally. The final return value will still mutate the original variable, but the variable inside the function will not mutate in response to side effects caused by the functions *it* calls. In order for this to be the case, it needs to explicitly expect a mutable variable. If the function that calls it supplies an immutable one, it's not mutated externally, but it *is* mutated internally.

This method ensures that functions act exactly the same way no matter whether a mutable or immutable value is passed, only differing in whether the final reassignment takes place or not. In order to accept either a mutable or immutable variable and keep its mutability status intact, you must set a parameter of type `Mutable<T>|T`.

## Stance on mutability

Corvin does not take the stance that mutability is a bad thing or should be avoided. However, in the interest of increasing the predictability of Corvin programs, it does make immutability the default behaviour. Aside from the extra `Mutable<T>` declaration, there is no extra work required to make and/or use a mutable variable.