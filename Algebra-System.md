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

Finally, constants that can be combined will be calculated immediately. This is another exception to not concerning itself with any values. An expression such as `5*2` will just become `10`. Something like `2^.5`, though, does not yield an exact value, and thus cannot be immediately simplified. I need to look into this more, to see if there is an inexpensive way to calculate whether an operation will yield a number that can be stored as a new constant. An easy rule might be to only allow integers as constants.

## Canonicity

