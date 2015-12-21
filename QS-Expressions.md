#[[home|QueScript]]/{expressions}
{expressions} can be used inisde quescript. {expressions} are in realtime evaluated operations and functions that can use variables. 

{expressions} always need to be inside a {} bracket. They can use variables, strings, operands and functions. Strings can be added to each other like numbers, and if the result is a string, a string is returned.

###[[Usage|QS-Expr-Usage]]  
###[[Variables|QS-Expr-Variables]]

###Operators

    ^   power of
    %   modulo
    *   multiply
    /   division
    +   addition
    -   substraction
    ==  equal
    !=  not equal
    gt  (>) greater than
    st  (<) smaller than 
    ge  (>=) greater equal than
    se  (<=) smaller equal than
    &&  logical AND
    ||  logical OR

    =   assign value to a variable: var = value

###Functions

    RANDOM()      returns 0..1
    SIN(rad)      sine of angle
    COS(rad)      cosine of angle
    TAN(rad)      tangens of angle
    ASIN(val)     ArcSine of value
    ACOS(val)     ArcCosin of value
    ATAN(val)     ArcTangens of value
    SINH(val)     Hyperbolic Sine
    COSH(val)     Hyperbolic Cosine
    TANH(val)     Hyperbolic Tangens
    RAD(deg)      returns radian
    DEG(rad)      returns degrees
    LOG(val)      natural logarithm (base e)
    LOG10(val)    base 10 logarithm
    ROUND(val)    returns to the closest integer
    FLOOR(val)    returns to the closest integer <= val
    CEILING(val)  returns to the closest integer >= val
    SQRT(val)     square root
    MAX(val, ...) returns the biggest value
    MIN(val, ...) returns the smallest value

    IF(<condition>, <execute if true>, <execute if false>)

###Example

for example if index has the value of 5:

    {'text[' + (index * 3) + ']'} returns 'text[15]'

but in this case (if value is 'text'):

    {if('text' == value, 1, 0)} returns 1

further examples:

    {sin(rad(angle))}
 
    {if(value == 10, value / 2, value ^ 2)}

if var1=1, var2=10, var3=9 then

    {max(var1, var2, var3, 7)} returns 10

###Variables

It is not necessary to create variables befor using, although it is recommended. If the variable doesnt exist, a new one is created and set to value 0.

    {var1} returns 0

you can assign values to a variable:

    {var1 = 5} returns 5

if the {expression} is an assignment to a variable, it also returns the value of the variable.

if you want to set a variable only if it wasnt set before than you can do this:

    {var1 = if(var1 == 0, 34, var1)} returns 34 (if var1 didnt exist before)

there are multiple domains for variables. with the '?' and the '??' prefix you can tell in which domain you want to create the variable if it doesnt exist:

    {var1 = 4} will create var1 inside the global domain
    {?var1 = 4} will create var1 inside the que domain
    {??var1 = 4} will create var1 inside the local domain 