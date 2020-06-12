# Design decisions: The Circle-Ellipse Problem

Providing an intuitive solution to the Circle-Ellipse Problem is one of the pillars of the Corvin language.

## The Circle-Ellipse Problem and Variance

See the variant page.

## The Circle-Ellipse Problem and Duck Typing

Duck typing may form an interesting way of dealing with some issues. As is explained on the variant page, Corvin will handle subsets and supersets differently when it comes to inheritance.

Instead of an object, a superset of that object may be used, since no functionality is missing from it. What you might do is make an ellipse inherit from a circle. Since the ellipse is a supertype, and duck typing is in effect, the ellipse will automatically be allowed where a circle would be. However, this is where we run into a problem. In some cases, what we're looking for is a circle. In other words, we specifically want an ellipse whose `r1` and `r2` are equal. The problem with this is that since the ellipse is treated as extending the circle's *functionality*, duck typing won't recognise an ellipse as a circle, even if it satisfies this constraint.

This is where subsets come in. Instead of making an ellipse a superset of a circle, we can make a circle a subset of an ellipse. In this case, the functionality will be the same (Corvin does not allow removing functionality in subset inheritance) but with a constraint in place. If we have a circle, we have an ellipse by definition because a circle is a subset. Subsets are not separate classes; the internal type Corvin maintains for the object is `Ellipse`, but if we have a function that asks for a parameter that is a circle, we can only pass in ellipses whose `r1` and `r2` are equal. In other words, supersets contain functionality, and subsets contain constraints. It's possible for constraints to be evaluated via duck typing, in which case an inheritance structure wouldn't even be required (though in this case it would probably be desirable, as a Circle class might just have an `r` property).

Similarly, constraints may be violated if you do not explicitly care about them. For example, if we wish to add a circle to a list of circles, there is no issue. But if what we want to add is an ellipse, the resulting list can no longer be a list of circles. If we store the list as an array of circles, there will be an issue, and an error will be generated. However, if we're currently keeping track of it as an array of ellipses, there will be no issue. The constraint is not in play, so we can violate it as we please. Even if it was passed in as an array of circles, this will, in the majority of cases, not matter, since functions in Corvin will use objects by value rather than by reference by default, keeping side effects to a minimum.

In essence, we can write constraints on their own without an inheritance structure, and they will accept values that conform to this constraint, no matter what kind of value it might be. For example, imagine a constraint called `NamedThings` that just asserts that the object in question has a `name` attribute. This is the essence of duck typing, but packaged as just one feature of constraints, which should highlight their flexibility.