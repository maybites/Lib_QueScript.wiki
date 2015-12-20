{expressions} can be used inisde quescript. {expressions} are in realtime evaluated operations and functions that can use variables. 

{expressions} always need to be inside a {} bracket. They can use variables, strings, operands and functions. Strings can be added to each other like numbers, and if the result is a string, a string is returned.

[[Usage|QS-Expr-Usage]]  
[[Variables|QS-Expr-Variables]]

###Operators

    ^   power of
    %   modulo
    *   multiply
    /   division
    +   addition
    -   substraction
    ==  equal
    !=  not equal
    gt  (&gt;) greater than
    st  (&lt;) smaller than 
    ge  (&gt;=) greater equal than
    se  (&lt;=) smaller equal than
    &&  logical AND
    ||  logical OR

    =   assign value to a variable: var = value


###Example

for example if index has the value of 5:

    {'text[' + (index * 3) + ']'} = 'text[15]'

but in this case (if value is 'text'):

    {if('text' == value, 1, 0)} = 1

further examples:

    {sin(rad(angle))}
 
    {if(value == 10, value / 2, value ^ 2)}

if var1=1, var2=10, var3=9 then

    {max(var1, var2, var3, 7)} = 10

###Variables

It is not necessary to create variables befor using, although it is recommended. If the variable doesnt exist, a new one is created and set to value 0.

    {var1} = 0

you can assign values to a variable:

   {var1 = 5} = 5

if the {expression} is an assignment to a variable, it also returns the value of the variable.

if you want to set a variable only if it wasnt set before than you can do this:

   {var1 = if(var1 == 0, 34, var1)} = 34 (if var1 didnt exist before)

there are multiple domains for variables. with the '?' and the '??' prefix you can tell in which domain you want to create the variable if it doesnt exist:

   {var1 = 4} will create var1 inside the global domain
   {?var1 = 4} will create var1 inside the que domain
   {??var1 = 4} will create var1 inside the local domain 