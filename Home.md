## Welcome to Rosie!

Rosie is a small scripted language used for my other programming projects (example: mesh loading, serialization...).

Let's Ros' it up!

***

## Primitives:
int, float, boolean, string

## Reserved functions:
`print`

## Define variables (type is implicitly defined):
`x = 1.0;`
`y = x;`

## Function call:
`x = add(2.0, 3.0);`
`print(x);`

## Inline commenting:
`# x = 1; 

## Multi-line commenting:
`## x = 1; 
 `
 `next line still commented #`

## Define scope:
`x = {a = 2.0; b = 6; c = { d = 21.0; };};`

## Define array: (an array is a considered a type of scope with anonymous variable names. The access keys are the indices).
`y = {2.0, a, c};`
`b = y.1;`

## Note on the terminators: can be either a comma or a semicolon

## Note on the scope/arrays termination: The last statement does not need a terminator, the } is considered as a terminator

## Variable access outside of scope (example below should print 21):
`y = 21`
`x = {a = 2.0; b = y; print(b);};`

## Access/set member
`w = x.a;`
`w = x.2;` for access of third element of array

## To be implemented - Define function (can return as many result with "=>" as necessary): 
`myFunc(a, b) = `
`{`
`=> a+b;`
`=> a-b;`
`};`