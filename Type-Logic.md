# Concept: Type Logic

Because of the complex ways in which `classes` and `variants` interact, as well as the presence of multiple inheritance, precise control over which types functions, variables and operators may expect is useful.

For example, you might wish to restrict a number to having a `Real`, `Rational` value as opposed to an `Imaginary` or `Irrational` value. How do you implement this restriction? This is where type logic comes into play.

Each type logic expression can be read as its own independent type, with complicated relations to other, existing types.

## Expressions

Type logic essentially concerns itself with providing an easy way to perform a variety of checks on variable, argument and operand types. Type logic expressions are essentially a string of types (`classes` and/or `variants`) joined by logical operators. For example, to check if an instance is both `Real` and `Rational`, the corresponding type logic expression looks like this:

    Real&Rational

This expression can be put to use in defining the types of variables or functions. For example:

    Real&Rational r = 5;
    foo( Real&Rational bar ) {
        return bar**2;
    }

It can also be used to check if a value is of a certain type:

    out( 5 of Real&Rational ); // > true

Which is basically a shorthand for:

    out( 5 of Real && 5 of Rational ); // > true

## Operators

The operators are, in order of precedence, `!`, `~`, `&`, `^`, `|`.

* `!x` - NOT: Excludes `x` and its children.
* `~x` - XNOT (for lack of a better name): Excludes `x` but not its children.
* `x&y` - AND: Requires both `x` and `y` types.
* `x^y` - XOR: Requires either `x` or `y` types, but not both.
* `x|y` - OR: Requires `x` or `y` types.

One thing to keep in mind is that excluding a type using `!` will exclude all of its children and parents. Excluding a type using `~` will exclude all of its parents. The reason for this is that anything that accepts a type must also accept all of its children. If a type is excluded with `!` or `~`, it means that if it could take any of its parents, not all of the children of those parents would be allowed, violating the type safety mechanisms Corvin has in place. `!` excludes its children because each of its children is also allowed to take the place of that type. 

The `~` operator is principally intended to cover cases where you might want to allow all child types of another type, but not the main type itself. For example, consider wanting to allow all specialised `AnimalShelters`, but not `AnimalShelters` that can take more than one `Animal`. This could be expressed as `AnimalShelter&~AnimalShelter`.

// TODO: Think through consequences on whether this could violate type safety and how to prevent it!!!

// TODO: You'd normally want to XOR child types, not OR them as is implied. Think of a way around this!