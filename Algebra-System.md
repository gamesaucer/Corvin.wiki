# Design decisions: Algebra System

I want Corvin to feature an algebra system can maintain an exact representation of any algebraic number. This includes term rewriting rules to give each expression a canonical form. Transcendental numbers and functions can of course not be simplified as easily. Where possible, Corvin should eliminate them. Otherwise, Corvin should keep them and approximate them when asked for output.

Some considerations need to be made. For example, nested functions without algebraic results may become prohibitively expensive to approximate. In this case, approximations will need to be made in order to prevent asking for a result from taking too long and hanging up a program. One solution for this is to store both an exact and an approximated value at the same time. When terms are rewritten, these approximations are recalculated using prior approximations and exact values. This should come at a slight performance cost for each individual calculation, but should make for a program that runs much more smoothly.

One downside is that this sort of approach will make lazy evaluation very difficult, if I want it to be a general feature of Corvin. Perhaps not impossible, though, if errors are ignored until approximation is actually asked for. And naturally, errors can be eliminated entirely by destroying a node, such as by multiplying it by 0. In this case, the underlying code errors, but since a value is never requested, the error never needs to be thrown.

## Syntax Tree

Corvin's algebra will be stored in a simple syntax tree. Each node can take either a variable, an operator, or a constant. In Corvin's case, since I wish to eliminate mutability wherever possible, variables and constants can be thought of as essentially the same thing under most circumstances. One exception is storing a formula with unknowns that are to be filled in later, should I choose to have Corvin support this feature as part of its number system.

Each constant or variable node will be a leaf node, since these represent our exact values. There is the exception of transcendental constants such as _e_ or _pi,_ which will instead be references. Each operator node, then, will take its operands as leaves. 

## Rewriting

One of the most important things Corvin's algebra system must be able to do, is rewrite each expression into a canonical form, to make sure that equivalent expressions (Such as `x*x`, `x^2` and `x*x*x/x`) are represented the same way and can be compared simply through looking at their structure, rather than needing to calculate any values.

Another very important point to make is that rewriting expressions should not have to concern itself with the actual value of the expression. Some exceptions exist, such as adding 0, multiplication by 0 or 1 and raising to the 0th or 1st power. Regardless, it should be relatively inexpensive to combine algebra trees. Just instead of calculating numeric values, Corvin will be rearranging and combining syntax trees.

Finally, constants that can be combined will be calculated immediately. This is another exception to not concerning itself with any values. An expression such as `5*2` will just become `10`. Something like `2^.5`, though, does not yield an exact value, and thus cannot be immediately simplified. I need to look into this more, to see if there is an inexpensive way to calculate whether an operation will yield a number that can be stored as a new constant. An easy rule to help with this might be to only allow integers as constants.

## Canonicity

There needs to be a single canonical way to represent each equivalent expression, so that comparisons become much easier by requiring compared trees to be identical. This has a couple of implications. 

### Reordering children

It's not obvious that `+ a b` is the same as `+ b a`, especially if `a` and `b` are large, complex trees in and of themselves. It makes sense to decide on a canonical order for operands. The question is, how do we define such an order?

I believe the simplest way to reorder them would be to walk the tree in a specified manner, after all other parts of the tree have been reduced to canonical form. For each node, we could take its `string` value and compare it to the `string` value of the equivalent node in the other tree that we are walking. If ever they are unequal, we have a basis for deciding whether one is greater than the other, essentially just based on alphabetical or ASCII order. It might make sense to simply define a method that stringifies trees and to compare those strings as well, depending on which method turns out faster. In the end however, whether we walk the tree from the bottom up, or whether the tree recursively defines its own canonical textual representation, it will provide us the necessary comparison.

One issue with this method still remains: how to represent variables.

Is `x^y` the same as `y^x`? In isolation, and without knowing the value of the variables, the answer is yes. However, if we take a look at the following, it's clear that there is an inequality: `(x^y)^(y^x)` versus `(x^y)^(x^y)`. If we set one value of `x` or `y`, the other is automatically determined. And since exponentiation is non-commutative, the difference in how they are applied does matter. If we treat different variables as being the same, then `x^y` and `y^x` will be falsely judged to be equivalent.

However, we have yet another problem. If we do not treat all variables as equivalent, then when comparing the two separate expressions internally represented as `x^y` and `y^x`, they will falsely return as unequal!

This requires context-sensitive representation within the trees to establish a canonical order of operands, and indeed establish equality in general. We clearly cannot treat variables as equal, and we also cannot use the internal representation. One other method, then, remains: using external representation. If we compare two functions, we can simply replace the arguments they take with strings. For example, where a function `f1(x,y) = x^y` and `f2(y,x) = y^x` are compared, all we need to do is to fill in the arguments `('a','b')` so that both representations will be reduced to `^ 
a b`, which is clearly the same as the other. This also opens up the path to introducing variables as part of a comparison. To go back to `f1(x,y) = x^y` and `f2(y,x) = y^x`, if we wish to compare whether these functions are the same when we enter the variables in a different order for each, the answer would be no. Think of it like this: `f3(a,b) = f1(a,b)` and `f4(a,b) = f2(b,a)`, then `f3` and `f4` are not equivalent, even though `f1` and `f2` are, and even though `f3` and `f4` use only those two functions. In other words, the equality of two functions will depend on the context in which they are used. This context can only be correctly established from outside, so using an external representation is definitely a requirement for correct ordering and comparison of trees.

### Commutative operators

Commutative operators provide somewhat of an issue, since the expression `x+y+z`is the same as `z+y+x`, but they are displayed in a different form if parsed left-to-right. One thing that might make this easier is to allow more than two children on commutative operator nodes, so that it becomes much easier to reorder the values to fit a canonical form. The above would then in both cases be represented as `+ x y z` after ordering the values instead of either `+ (+ x y) z` or `+ (+ y z) x`.

### Negatives

Negatives provide us with yet another conundrum. After all, `a + -1` is equivalent to `a - 1`. How can we reconcile this difference? One path we could take is to get rid of all negative numbers, and instead represent those two as `a + (0 - 1)` and `a - 1`. This does require us to see that `a + (0 - b)` is equal to `a - b`, but this is relatively trivial.

Another option could be to allow only the negative constant `-1`, so that all negative numbers will simply be represented as `-1 * n`. Either of these solutions would allow us to remove the unary `-` operator when acting on variables, simplifying the syntax tree again, and getting one step closer to a canonical representation.

### Trigonometric equalities

The functions `sin(x + .5pi)` and `cos(x)` are equivalent. This means that one of the two needs to be eliminated to establish canonicity. This is also true for `csc(x + .5pi)` and `sec(x)`. At the same time, `1/sin(x)` is also equivalent to `csc(x)`, and `1/tan(x)` is the same as `1/cot(x)`. This reduces six trigonometric functions down to two.

###