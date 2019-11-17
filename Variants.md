# Concept: Variants

In Corvin, `variants` are conditions that can be applied to `classes`. They take the form of assertions that are applied to restrict properties of the `class` in question to create a specific subset of instances of that `class` that satisfy the assertion.

A `variant` can never stand on its own; it must always apply to another `variant` or a `class`, from which it follows that all `variants` are ultimately children of `classes`. These `variants` can be treated similarly to child `classes`; variables and instances can be declared as belonging to a `variant`.

## Declaring a `variant`

A `variant` declaration may look as follows:

    // Parent class declaration
    class AnimalShelter () {
        Animal[] animals = new Animal[]();
        putAnimal( @Animal a ) {
            animals.push( a );
        }
    }
    
    // Variant declaration
    variant CatShelter restricts AnimalShelter { assert( animals of Cat[] ) };

The assertion that `CatShelter.animals` needs to be `Cat[]` instead of `Animal[]` propagates throughout `CatShelter` as a subtype of `AnimalShelter`. Once we know that `animals` is of type `Cat[]`, we know that `animals.push` can only expect a `Cat`, not an `Animal`. This in turn means that its argument, `a`, must be `Cat`. In other words, when trying to invoke `putAnimal` on an instance declared to be a `CatShelter`, it _must_ take `Cat` or one of its child `classes` or `variants`.

## Instantiating a `variant`

a `variant` cannot be instantiated. However, it is possible to create an instance of the `class` it restricts that satisfies its assertion in the exact same way you might expect to instantiate a `class`:

    CatShelter cs = new CatShelter();

`cs` here is really just a an instance of `AnimalShelter` that happens to satisfy the `CatShelter` restriction.

As explained in the "Inheritance" section, child `classes` inherit child `variants`. This means that an expression such as `CatShelter` is actually ambiguous, since it tells us what restrictions the produced instance needs to satisfy, but not what `class` to instantiate. To resolve this problem, `new CatShelter()` is interpreted as `new CatShelter&AnimalShelter()`, creating an `AnimalShelter` instance, since that is the class `CatShelter` itself restricts. For more info on how this sort of expression works, see the [Type Logic](#) page.

## Coercion and casting

One advantage of this method is that it's easy to coerce a `variant` to be less restricted. For example, an `Integer` can be coerced to a `Rational`. As such, it means that any variable, parameter or operand that's expected to be `Rational` can automatically also deal with an `Integer`. If ever the restriction on `Integer` is violated, it can simply be coerced to the `Rational` variant. So for example, the following is entirely allowed, and results to the `CatShelter` being coerced to `AnimalShelter`:

    AnimalShelter as = new CatShelter();
    as.putAnimal( new Dog() );

It's still the same instance, except that the program now recognises that it no longer satisfies the restriction. If you wish to prevent this coercion from taking place, you can do the following, which in this case will generate a compile-time type error because the compiler understands that an explicit `CatShelter` can only take a `Cat`, and not its parents:

    AnimalShelter as = new CatShelter();
    as.putAnimal( new Dog() );

This ensures type safety, while still allowing an `AnimalShelter` to take any `Animal`; it merely means that once you place a `CatShelter` into an `Animal` variable, it can cease to be a `CatShelter` at any time. 

    AnimalShelter as = new CatShelter();
    out( as of CatShelter ); // > true
    as.putAnimal( new Dog() );
    out( as of CatShelter ); // > false

If you wish for an `AnimalShelter` to be able to be used as a `CatShelter`, you could employ one of the following methods:

* You can cast it directly, which may generate a runtime type error and thus must happen in a `try/catch` block or in a throwing `function` (a `function` that is declared to throw certain errors) to compile without warnings, and potentially an error.
* You can create or employ a `function` that takes an `AnimalShelter` and returns a `CatShelter`. For example, the `Math.floor` `function` will never throw, and will always return an `Integer` even though it can take any `Number`.
* You can create a multiple dispatch `function` that takes an `AnimalShelter` _or_ a `CatShelter`, which will cause the restriction that `CatShelter` places on its members to be evaluated during runtime, meaning that an `AnimalShelter` passed into it could potentially be used as a `CatShelter`. This is even possible if it was never declared as a `CatShelter` to start with, but simply doesn't contain any other `Animals`.

## Parameter restriction

Parameter restrictions allow restrictions that apply to the argument passed in to propagate through the `function` to restrict the values that other parameters may take. For example, recall our definition of the `AnimalShelter` `class` and the `CatShelter` `variant`. If we wish to add a `function` alternative to `AnimalShelter.putAnimal` that is similarly restricted, but part of the `Animal` class, we can declare it as such:

    Animal.putInShelter( AnimalShelter @as restricts this ) {
        as.animals.push( this );
    }

In this case, `this` is treated as a parameter that all instances inherently provide to their `functions`. If you try to call `Animal.putInShelter`, it will make sure that `this` is of a type it supports with the given `AnimalShelter`. So the following code will result in a compile-time type error, because a `CatShelter` does not support `Dog` to be pushed onto `animals`, as it is of type `Cat[]`:

    Dog d = new Dog()
    CatShelter cs = new CatShelter();
    d.putInShelter( cs );

It's also possible to create a standalone function with the same purpose:

    putAnimalInShelter( AnimalShelter @as restricts a, Animal @a) {
        as.animals.push( a );
    }

Unlike a multiple dispatch `function` the restriction is not evaluated at runtime. This is simply a way to expand what a single `function` is capable of by broadening the parameter types it can take while keeping all operations type-safe.

## Inheritance

A `variant` can extend a `class`, as demonstrated before, to create a subset of instances of that `class`. A consequence of being a strict subset it that it makes it useful to be able to talk about child `classes` of the restricted `class` in terms of the same restriction. Therefore, `classes` will also inherit the `variants` from their parent. This comes with some implications that will be discussed in the "Variables" section.

A `variant` can also restrict another `variant`, in which case the assertions of the restricted `variant` also apply to the newly declared one, in addition to any new assertions.

A `class` cannot extend a `variant`. What this would imply is that this class is _always_ restricted, which would break type-safety, since it can no longer be coerced to a less restricted form. Instead, this can be declared through `boolean` logic on the variable level, as explained in the "Variables" section and the [Type Logic](#) page.

//TODO multiple inheritance

## Variables

A variable can be declared to be of a certain `variant`, such as `CatShelter`. It is worth keeping in mind, however, that this means that this variable might not contain a `AnimalShelter` instance. It could also contain an instance of any child `class` of `AnimalShelter`. In other words, `CatShelter` on its own is neither a strict subset nor a strict superset of `AnimalShelter`. This is not usually an issue, since instances of a child `class` can simply be coerced back to less restricted instances of that `class`.

If you wish to declare a `CatShelter` that _must_ be an instance of a child `class` of `AnimalShelter`, it must be declared in addition to `CatShelter`. If the child class is called `ShelterSubClass`, such a declaration would look like `ShelterSubClass&CatShelter`. For more on how this works, see the [Type Logic](#) page.