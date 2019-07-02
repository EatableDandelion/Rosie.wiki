## Welcome to Rosie!

Rosie is a small scripted language used for my other programming projects (example: mesh loading, serialization...).

Let's Ros' it up!

***

## Primitives:
int, float, boolean, string

## Reserved functions:
`print`

## Define variables (notice that the type is implicitly defined):
`x = 1.0;`
`y;`
`y = x;`

## But if not writing the type bothers you:
`float x = 1.0;` also works!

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
`x = {a = 2.0; b = 6; e = 21.0;};`

## Access/set member
`w = x.a;`

## Define function (can return as many result with "=>" as necessary): 
`myFunc(a, b) = `
`{`
`=> a+b;`
`=> a-b;`
`};`