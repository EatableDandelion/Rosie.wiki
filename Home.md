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

## Define a new type (only pure object structures for now):
`define Position(float x, float y, float z);`

## Instantiate a non-primitive type (again, implicitly defined type):
`position = Position(1.0, 2.0, 3.0);`

## Access/set member
`w = position.x;`
`position.x = 4.0;`

## Alternative to define classes:
`x = {a = 2.0, b = 6, y = {c = 7.0, d = 8.0}, e = 21.0};`
