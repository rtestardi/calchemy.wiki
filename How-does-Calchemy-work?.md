_"A number is meaningless without units!"_ -- a mechanical engineering professor at University of Virginia

Every "number" in Calchemy is represented as a structure containing both a coefficient and an array of dimensional exponents:

    class Unit {
      double coefficient;
      int exponents[0..7];
    };

The exponents represent the power of each of the various "base dimensions" understood by Calchemy:

    exponents[0] = power of MASS  (represented as kilograms externally and grams internally)
    exponents[1] = power of LENGTH  (meters)
    exponents[2] = power of TIME  (seconds)
    exponents[3] = power of TEMP  (degrees K)
    exponents[4] = power of STORAGE  (bits)
    exponents[5] = power of MONEY  (dollars)
    exponents[6] = power of CURRENT  (amperes)
    exponents[7] = power of SUBSTANCE  (moles)

The various math operations are applied to both the coefficient and the exponents of each "number", as follows:

* Addition -- only allowed if the left-hand-side (lhs) and right-hand-side (rhs) have identical exponents; result.coefficient = lhs.coefficient + rhs.coefficient; result.exponents = lhs.exponents.

* Subtraction -- only allowed if the left-hand-side (lhs) and right-hand-side (rhs) have identical exponents; result.coefficient = lhs.coefficient - rhs.coefficient; result.exponents = lhs.exponents.

* Multiplication -- result.coefficient = lhs.coefficient * rhs.coefficient; for (i in 0..7) { result.exponents[i] = lhs.exponents[i] + rhs.exponents[i]; }

* Division -- result.coefficient = lhs.coefficient / rhs.coefficient; for (i in 0..7) { result.exponents[i] = lhs.exponents[i] - rhs.exponents[i]; }

* Exponentiation -- only allowed if rhs is dimensionless (i.e., all rhs exponents are 0); result.coefficient = lhs.coefficient ^ rhs.coefficient; for (i in 0..7) { result.exponents[i] = lhs.exponents[i] * rhs.coefficient; }

Then, we define our base units with coefficients of 1.0 and a single (different) exponent equal to 1 for each:

    gram = (1.0) [1, 0, 0, 0, 0, 0, 0, 0]
    meter = (1.0) [0, 1, 0, 0, 0, 0, 0, 0]
    second = (1.0) [0, 0, 1, 0, 0, 0, 0, 0]
    deltaK = (1.0) [0, 0, 0, 1, 0, 0, 0, 0]
    etc.

Scalar numbers are represented by all exponents being 0, like pi:

    pi = (3.14159) [0, 0, 0, 0, 0, 0, 0, 0]

Numerator terms are represented by positive exponents and denominator terms are represented by negative exponents.

Then we define derived units in terms of the base dimensions.

For example, since a liter is a cubic decimeter (and a decimeter is 0.1 meter), a liter is defined as:

    liter = (0.1 meter)^3

Following the rules above, this becomes:

    liter = (0.1^3) [0, 3, 0, 0, 0, 0, 0, 0]

And a newton is a kilogram (and a kilogram is 1000 grams) meter per second^2:

    newton = (1000 gram) * meter / second^2

Again, following the rules above, this becomes:

    newton = (1000.0) [1, 1, -2, 0, 0, 0, 0, 0]

Ultimately, when we run thru a few more derived units, we come up with a term for horsepower:

    horsepower = (745.699) [1, 2, -3, 0, 0, 0, 0, 0]

2 horsepower would of course be:

    2 horsepower = (2*745.699) [1, 2, -3, 0, 0, 0, 0, 0]

Coincidentally, a watt is:

    watt = (1.0) [1, 2, -3, 0, 0, 0, 0, 0]

Obviously, we can divide a horsepower by a watt and get a dimensionless result:

    horsepower/watt = (745.699) [0, 0, 0, 0, 0, 0, 0, 0]

# Solving for a Unit

When the user evaluates "expression ? unit", Calchemy simply treats the "?" as a low precedence division -- dividing the result of the left-hand-side by the right-hand-side, using the same rules above!  If the result of the divide is dimensionless, then we know we had a "dimensional match", so we print the resulting coefficient along with the name of the "unit" asked for!  Otherwise, if the result of the divide is not dimensionless, we print a "dimensional mismatch" error, indicating which exponents need to be added to the left-hand-side to match the right-hand-side.

That's about all there is to it!

# Solve By Dimensional Analysis

The tricky part comes when the user uses a ";" in an equation instead of a "*" or "/"!  What Calchemy does in response is evaluate the left- and right-hand-sides 4 different ways:

1.	left * right
2.	left / right
3.	(1/left) * right
4.	1/(left * right)

If any of these result in a final dimensionless result, that result is printed, along with the interpretation that worked!

# Overloaded Units

Units like "lb" may be defined multiple ways (like, as lbf and lbm):

    lbf,lb = (4.44822) [1, 1, -2, 0, 0, 0, 0, 0]
    lbm,lb = (453.592) [1, 0, 0, 0, 0, 0, 0, 0]

Just like with solve by dimensional analysis, when the user uses an overloaded unit like this in an equation, Calchemy evaluates all possible interpretations of the unit!

And again, if any of these result in a final dimensionless result, that result is printed, along with the interpretation that worked!

# Free Units

Finally, what happens when the user uses a unit Calchemy does not understand, like "barleycorn" -- oops, we understand that one! -- how about "corneybarrels"...  When Calchemy encounters an unknown unit, it simply defines a new base unit for the duration of the equation, and so long as these new base units "cancel out" (i.e., end up with exponent value of 0) when the final result is calculated, Calchemy is happy and prints the result!
