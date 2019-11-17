# Documentation: Operators

## General

* `x=y` - Assign `y` to `x`.
* `x:y` - Cast `x` to type `y`.
* `x==y` - Test whether `x` and `y` are equal.
* `x.y` - Property `y` of `x`.

## Type Logic

* `x|y` - OR: Of type `x` or `y` or both simultaneously.
* `x&y` - AND: Of type `x` and `y` simultaneously.
* `x^y` - XOR: Of type `x` or `y`, but not both.
* `!x` - NOT: Not of type `x`.
* `~x` - NOT: Not of type `x`, but allowing children of `x`.

## Parameters

* `$x` - Request `x` by value.
* `@x` - Request `x` by reference.

## Arguments

* `$x` - Pass `x` by value.
* `@x` - Pass `x` by reference.

## Booleans

* `x||y`, `x|y` - OR: `x` or `y` or both are true.
* `x&&y`, `x&y` - AND: `x` and `y` are both true.
* `x^^y`, `x^y` - XOR: `x` or `y` are true, but not both.
* `!x`, `~x` - NOT: `x` is false.

## Floating Point Numbers

// TODO: Decide whether floats and possibly ints should be a thing, and how they should be dealt with
// TODO: Possibly add bitwise operators?

## Exact Numbers:

* `-x` - Negate sign of `x`.
* `/x` - Reciprocal of `x`.
* `x-y` - Subtract `y` from `x`.
* `x+y` - Add `y` to `x`.
* `x*y` - Multiply `x` by `y`.
* `x/y` - Divide `x` by `y`.
* `x%y` - `x` modulo `y`.
* `x**y` - Raise `x` to the `y`th power.

## Strings