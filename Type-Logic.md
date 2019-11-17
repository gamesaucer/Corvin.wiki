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
* `~x` - XNOT: Excludes `x` but not its children.
* `x&y` - AND: Requires both `x` and `y` types.
* `x^y` - XOR: Requires either `x` or `y` types, but not both.
* `x|y` - OR: Requires `x` or `y` types.

// TODO: Think through consequences on whether this could violate type safety and how to prevent it!!!