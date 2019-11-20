# Design decisions: The Null Antipattern

In most languages, what does `null` mean? Well, it means "nothing"... But really, how is that ever useful just by itself? It is incredibly generic and doesn't tell us anything about *why* we got "nothing", and forces the programmer using the function that returns `null` to deal with it based on the limited info they have. If `null` is handled incorrectly by the programmer, which may or may not be because they misinterpreted the meaning of `null` in this context, the program might continue running but introduce bugs much further down the line.

This is the reason that I do not wish to introduce `null` into Corvin.

## How to avoid the Null Antipattern

There are several ways in which we can deal with an absence of `null`... and in the process improve our code.

## How NOT to avoid the Null Antipattern

### Returning other generic values

Yes, JavaScript, I'm looking at you and your `indexOf` function. To be fair, users of `indexOf` basically have to know what it returns in case of failure to even use it at all, so there's usually not a big risk of causing bugs, but it's still a risk factor that should be eliminated. In case you don't know what `indexOf` does:

"The `indexOf()` method returns the first index at which a given element can be found in the array, or -1 if it is not present." -- MDN

The `indexOf` function also works on `String` in much the same manner, returning the index of the first occurrence of a substring or `-1`.

There are some ways around this. One possible way is the Option pattern, or even a Null Object pattern. However, in this particular case I'd argue the issue is with the `indexOf` function itself and what it does. The *only* reason that this is a problem in the first place is that we're explicitly asking for the first match. If we ask for a specific array index and it does not exist, like so, guess what we get?

    let arr = [1,2,3];
    console.log( arr[15] );

In many languages this would generate something like an `ArrayOutOfBoundsException` or its equivalent, but in JavaScript we get `undefined`. Granted, `undefined` is just a variation on `null`, but what it does tell us is that this is the expected behaviour when accessing the *n*-th match of a set of matches, where the total amount of matches is smaller than *n*. In other words, JavaScript should return `undefined` when `indexOf` fails. This moves the problem to how arrays are used, rather than having to deal with the problem in one very specific function.

However, can we do better? I think we can. After all, we're asking for the *first* match, and we've already established that asking for matches at all is kind of like building a list of matches. In this case it just grabs the first, which might be all we need... so how can we combine this knowledge into something that suits our needs while avoiding `null` or `undefined`?

Oh, wait, it already exists and is called `Array.prototype.filter`. It returns an array with matches based on a function that we can write ourselves. Granted, this doesn't work for strings, and it returns the matches rather than their indexes, but one thing it does do is inform us of what such a function *should* do if it can't find any matches: return an empty array.

What `indexOf` should really have been is a function which returns an array of matches, possibly with an optional `limit` parameter to stop it from running after a desired number of matches has been obtained. This way we can avoid the overhead of obtaining possibly hundreds of matches where we only need the first.