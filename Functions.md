# Concept: Functions

## Tuple as parameter

Functions in Corvin have some interesting underlying properties.

For starters, functions can only ever take one argument, and an argument conforming to a single type: the `tuple`. A `tuple` is simply a set of ordered values of any form. For example:

    Tuple t = ( 1, "Hello World", true );

Wonder where those parentheses come from when calling a function? Right, it's a tuple. Wonder what the parentheses mean when defining a function's parameters? A tuple. Tuples are incredibly versatile, and can be used in any number of ways. For example, normally when you define a function you enter names for the parameters... But you can also enter values:

    String s = 'Hello ';
    Function f = ( s, String name ) { out( s + name ); }
    f( 'Turing' ); // > Hello Turing

You're partially applying the function, and when calling it again, you fill out the missing arguments. Take another example:

    ObjectInSpace ois = new ObjectInSpace();
    Real r1 = 6;
    Function setYZ = ois.setXYZ( r1, Real y, Real z );
    Real r2 = 12;
    Function setZ = ois.setYZ( r2, Real z );
    Real r3 = -5;
    ois.setZ( r3 );
    out( ois.getXYZ ); // > ( 6, 12, -5 )

When a function is only partially applied, it returns another function, until all its parameters have been satisfied.

## Tuple as argument

We're not done with tuples yet! Take this:

    ObjectInSpace ois = new ObjectInSpace();
    Tuple t = ( 6, 12, -5 );
    ois.setXYZ t;
    out( ois.getXYZ ); // > ( 6, 12, -5 )

Magic. Do try to avoid this, because it looks unusual and thus may be difficult for many programmers to understand, especially if they're not well-acquainted with the inner workings of functions in Corvin. It's much better to build the individual arguments and then construct the tuple when you're calling the function. This avoids storing the tuple in an unneeded variable as well.

## Tuples in tuples

    Function f = ( ( String name, Real&Positive age ), String address ) { 
        out( "$name lives at $address and is $age years old" );
    };
    Tuple person = ( 'James', 24 );
    f( person, '123 Example Street, Example City' );
        // > James lives at 123 Example Street, Example City and is 24 years old

Notice that we can either expect a `Tuple` type value as an argument, or fill in what format the tuple must follow exactly.

## Returning tuples

Functions only ever return one thing, and you guessed it, it's a tuple. However, return values are usually destructured. This happens for one of the following reasons:

1. The type of the return value is not expected to be Tuple, AND the tuple is 1 long, OR
2. There are multiple return values requested, AND the tuple has the same length as the amount of requested values.

Similarly, when using a return statement, a tuple is usually created from the provided arguments. The sole exception is if what you're returning is a single value which is already a tuple.

We can see this in action:

    Function f = () { return 1; };
    Tuple t = f();
    out( t ); // > ( 1 )

And also the reverse:

    Function f = () { return ( 1 ); };
    Real r = f();
    out( r ); // > 1

This is basically syntactic sugar to avoid unnecessary structuring and destructuring of tuples by individual programmers, while still allowing everything you can do with tuples such as partial application of functions in any manner desirable.

// TODO: Allow for partial application to not have to restate the parameters they're not providing an argument for!