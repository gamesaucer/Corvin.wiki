# Design decisions: The Null Antipattern

In most languages, what does `null` mean? Well, it means "nothing"... But really, how is that ever useful just by itself? It is incredibly generic and doesn't tell us anything about *why* we got "nothing", and forces the programmer using the function that returns `null` to deal with it based on the limited info they have. If `null` is handled incorrectly by the programmer, which may or may not be because they misinterpreted the meaning of `null` in this context, the program might continue running but introduce bugs much further down the line.

This is the reason that I do not wish to introduce `null` into Corvin. I don't know whether I'll be able to avoid it entirely, but I'll do my best.

## How to avoid the Null Antipattern

There are several ways in which we can deal with an absence of `null`... and in the process improve our code.

### Null Object Pattern

Instead of returning `null`, you can instead return an object that has defined, neutral behaviour. This instance can be of a child class of the return type, or of the return type itself. A Null Object provides a way for the object you're returning itself to deal with nully values, rather than offloading that responsibility onto the user of your function.

A straight-forward example is this: If you have a function that might return a list of answers, a lack of any answers should not be `null`, it should be an empty list. An empty list essentially functions as a Null Object for a list, so this is an easy way to fix that problem. It provides defined behaviour and it's clear what this behaviour means.

### Option Type

An option type essentially promises that it either holds an object that conforms to certain expectations, or nothing at all. Some languages may call this type `Maybe` or even integrate it into the type system as a "nullable" type: `String` is always a string, but `String?` is either String or `null`. This does not stop the programmer from encountering `null`, but at the very least it provides an expectation of when it's possible to encounter `null`, so that it doesn't have to be accounted for everywhere.

### Exceptions

If something happens that is sufficiently abnormal that you can't return a sensible value, throw an exception or an error. This has the advantage of indicating what has gone wrong to the programmer, and instead of just silently returning `null` which might remain unhandled until it turns up somewhere down the line causing issues, it immediately points out the source of the problem. Moreover, if this philosophy is consistently applied and things either return a non-`null` value or throw an exception, it means that all `null` checks can be replaced with `try/catch` blocks, which really isn't any more verbose than a ton of `null` checks all over the place and indicates intent a lot better. Some languages even require you to either `catch` or `throw` an exception, and not doing either will cause the program to not compile. This means it will be immediately obvious to the programmer when they forget to handle these edge cases.

## How NOT to avoid the Null Antipattern

### Returning other generic values

Yes, JavaScript, I'm looking at you and your `indexOf` function. To be fair, users of `indexOf` basically have to know what it returns in case of failure to even use it at all, so there's usually not a big risk of causing bugs, but it's still a risk factor that should be eliminated by making it consistent with other JavaScript features. In case you don't know what `indexOf` does:

"The `indexOf()` method returns the first index at which a given element can be found in the array, or -1 if it is not present." -- MDN

The `indexOf` function also works on `String` in much the same manner, returning the index of the first occurrence of a substring or `-1`.

There are some ways around this. One possible way is the Option pattern, or even a Null Object pattern. However, in this particular case I'd argue the issue is with the `indexOf` function itself and what it does. The *only* reason that this is a problem in the first place is that we're explicitly asking for the first match. If we ask for a specific array index and it does not exist, like so, guess what we get?

    let arr = [1,2,3];
    console.log( arr[15] );

In many languages this would generate something like an `ArrayIndexOutOfBoundsException` or its equivalent, but in JavaScript we get `undefined`. Granted, `undefined` is just a variation on `null`, but what it does tell us is that this is the expected behaviour when accessing the *n*-th match of a set of matches, where the total amount of matches is smaller than *n*. In other words, JavaScript should return `undefined` when `indexOf` fails. This moves the problem to how arrays are used, rather than having to deal with the problem in one very specific function.

However, can we do better? I think we can. After all, we're asking for the *first* match, and we've already established that asking for matches at all is kind of like building a list of matches. In this case it just grabs the first, which might be all we need... so how can we combine this knowledge into something that suits our needs while avoiding `null` or `undefined`?

Oh, wait, it already exists and is called `Array.prototype.filter`. It returns an array with matches based on a function that we can write ourselves. Granted, this doesn't work for strings, and it returns the matches rather than their indexes, but one thing it does do is inform us of what such a function *should* do if it can't find any matches: return an empty array.

What `indexOf` should really have been is a function which returns an array of matches, possibly with an optional `limit` parameter to stop it from running after a desired number of matches has been obtained. This way we can avoid the overhead of obtaining possibly hundreds of matches where we only need the first.

Something like this, perhaps. I whipped this up in just a few minutes. While it's probably not the most efficient it can be, its output upon not finding any matches (or indeed providing a `limit` of `0`) is `[]` which is vastly more helpful than `-1`.

    function findStringMatches( str, sub, limit = Infinity ) {
        let matches = str.matchAll( sub );
        let result = [];
        for ( let match of matches ) {
            if ( --limit < 0 ) break;
            result.push( match.index );
        }
        return result;
    }


    function findArrayMatches( arr, val, limit = Infinity ) {
        let result = [];
        for ( let index in arr ) {
            if ( limit <= 0 ) break;
            if ( arr[ index ] == val ) {
                result.push( Number( index ) );
                --limit;
            }
        }
        return result;
    }

#### Generator functions

Someone brought up that the above is not a good solution when you're looking through something that could potentially be of infinite length. You don't want to check everything, but just up to a point. It's often only the first occurrence that matters, so using a function like above would not only be slow, but overkill. The extra limit parameter helps with this, but there is a more elegant way.

Enter generator functions. Generators basically "pause" whenever they return (for which they use the `yield` keyword), and can be resumed afterwards. Generator functions are ideal for this, since you can just look through each index at your leisure. Essentially what you get is an iterator, but if you're only interested in the first index, you can use that and toss the rest of the iterator away. There may be a bit of overhead depending on the generator's implementation, but this can likely be worked out at compile time, making it negligible.

#### Negative indices

Either way, doing this opens up a ton of fun options, such as `array[-1]` being the last index, and bunch of related stuff. Using negative indices as "from the end" indicators also reduces boilerplate code for this kind of stuff. In essence you can just think of an array such as `[1,2,3]` repeating twice: `[1,2,3,1,2,3]` with 0 being the position in the middle, between `3` and `1`. When you get an entry, you get the one that follows the given position. Since the 0 position is just before the one, `array[0]` results in `1`. `array[-1]` then results in `3`.

In general, thinking of indices as positions *between* elements is more accurate anyway; if you take the train from Paris to Paris you don't need to even get on, after all. But once you get on the train to go somewhere, what you see between getting on and getting off at the next station is the entry, right in between station `0` and station `1`. By definition there's always one more station than legs of your journey, so the things you see between stations could be associated with either one of the stations they're in between, so long as you're consistent about it. 

That said, I like my arrays to start at 0 because of how they're stored in memory. You go to the location of a value and move over 0 spaces to get to the starting point. You then read the next "leg of your journey" and return the value. The number indicates the starting point relative to an address in memory, so 0 is more correct, since it just means the location is the same. This isn't consistent with the idea of negative indices, but reading outside of the bounds of an array you've defined isn't something you should be doing anyway, so it's just a different purpose for "free" language design space.