# Types

In Corvin, `types` are conditions that can be applied to [`classes`](#). They take the form of assertions that are applied to properties of the restricted `class` to create a specific subset of instances of that `class` that satisfy the assertion.

A `type` can never stand on its own; it must always apply to another `type` or a `class`, from which it follows that all `types` are ultimately children of `classes`. These `types` can be treated similarly to child `classes`; they can appear in the typing rules that apply to variables and they can be instantiated.

One thing to understand is that having an "instance" of a `type` really just means that it is an instance of the restricted `class` that matches the assertions that the `type` sets out. In other words, `types` are never truly instantiated. This makes it easy to coerce them to less restrictive `types`, for example from `Integer` to `Rational`. Thus, any `function` or `method` that expects a `Rational` can deal with an `Integer`, as whenever the assertion of `Integer` is violated, it is simply coerced into the `Rational` type. This does not actually change the instance, it only changes how the program understands the type of that value.

One thing to watch out for is unwanted coercion. if you place an `Integer` into a `Rational`-typed variable, it can be coerced into a `Rational` at any time. If you wish for it to stay as an `Integer`, either assign it to an `Integer`-typed variable, cast it to `Integer`, or use a `function` that outputs an `Integer` (such as the `floor` function). Since an `Integer`, once placed into a `Rational`-type variable, cannot be relied on to stay an `Integer`, it is illegal to pass it as-is into any functions that expect an `Integer`, even if during runtime, it really *is* an `Integer` at that point in time.

A `type` declaration may look as follows:

    // Parent class declaration
    class AnimalShelter () {
        Animal[] animals = new Animal[]();
        putAnimal( &Animal a ) {
            animals.push( a );
        }
    }
    
    // Type declaration
    type CatShelter restricts AnimalShelter { assert( Cat[] animals ) };

It really is that simple. The assertion that `CatShelter.animals` needs to be `Cat[]` instead of `Animal[]` propagates throughout `CatShelter` as a subtype of `AnimalShelter`. Once we know that `animals` is of type `Cat[]`, we know that `animals.push` can only expect a `Cat`, not an `Animal`. This in turn means that its argument, `a`, must be `Cat`. In other words, when trying to invoke `putAnimal` on an instance declared to be a `CatShelter`, it *must* take `Cat` or one of its child `classes` or `types`. So for example, the following would be illegal, and generates a compile-time error:

    CatShelter cs = new CatShelter();
    cs.putAnimal( new Dog() );

This solves the problem of type-safety in covariant parameters, since upcasting `CatShelter` to `AnimalShelter` simply rescinds the restriction on the instance. For example, in the following snippet, `CatShelter` is coerced to `AnimalShelter` automatically, preventing a runtime type error:

    AnimalShelter as = new CatShelter();
    as.putAnimal( new Dog() );

If you wish to prevent this coercion from taking place, it is possible to implement your own method to throw a runtime error if the `Animal` is not of the appropriate type, or alternatively, you can define a multi-method to separate out each of the different kinds of `Shelter` that `as` could hold.

Finally, the `restricts` keyword, as seen above in defining a `type`, also has another use: restricting parameters in functions. Consider the following:

    putAnimal( AnimalShelter as restricts a, Animal a ) {
        as.animals.push( a );
    }

This has a very similar function as the assertion made in the `CatShelter` declaration; in this case, whatever subtype of `AnimalShelter` may be passed in will be used to restrict the type of `Animal` that's allowed to be passed in as well. Since if a `CatShelter`-typed argument is passed in we can know per the definition of `CatShelter` that `as.animals` is a `Cat[]`, and thus that `a` must be `Cat`. This can also be done in methods, in which case it becomes possible to restrict the `this` keyword as well:

    Animal.putInShelter( Shelter s restricts this ) {
        s.animals.push( this );
    }

This has much the same effect as the function above. If you try to pass a `CatShelter` into this, it must follow that the `Animal` in question is a `Cat`. If this is not the case, a compile-time error will be generated.