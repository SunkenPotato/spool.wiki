# Syntax
Spool's syntax is currently very limited, consisting only of
- Bindings
- Expressions
- Blocks
- Identifiers
- Functions

There are many more features planned, of which the outline you can find on the [homepage](https://github.com/SunkenPotato/spool/).

## Identifier
Identifiers are any name associated to a binding (and in the future, structs and functions too).

Identifiers have to start with an ASCII alphabetic digit, i.e. anything from lower- and uppercase A-Z.

### Examples
```
x
y
1x <-- not allowed!
```

## Expression
An expression is anything that returns a value. Currently valid expression types are:
- Simple: Single literals, e.g. `4`, `4.0`, `"Hello, world"`
- Mathematical Expressions
- Binding references
- Blocks

### Mathematical Expressions
These are always evaluated left to right, regardless of order of operations. You can chain these infinitely and use any expression as an operand that does not evaluate to a string or an empty (unit) type.

#### Examples
```
5 + 5 
x + 5
5
10 / 5 + 1

5 + 3 / 4 <- This evaluates to 2, not 5.75
```

### Binding references
Binding references are simply an identifier of an existing binding

#### Examples
```
bind x = 5
x
```

### Blocks
Blocks are a collection of bindings and expressions which exist only inside their delimiters. \
Bindings defined outside of the block are accessible to the inner block, but not vice-versa. \
A block is defined as `{ ... STATEMENTS ... }` \
The last statement of the block is returned as its value when the block is evaluated, meaning you can use blocks also as values for bindings.

#### Examples
```
bind x = 5
{
   bind y = x + 5
   y
}
bind z = y // Error: y doesn't exist in this scope
```
```
bind x = {
   bind y = 5
   y + 10
} <-- x = 15
```

## Bindings
Bindings consist of an [**identifier**](#identifier) and an [**expression**](#expression).

They are defined with the keyword `bind`.

Currently, spool doesn't support mutating bindings, though it is a planned feature. At the moment, you can "replace" bindings with ones that have the same name, effectively "mutating" it.

### Examples
```rs
bind x = 5
bind y = x + 5
bind z = x + y / 10
bind w = "Hello, world"
```
```
bind x = 5
bind x = 10
```

## Function
Functions consist of an [**identifier**](#identifier), [**parameters**](#binding-references), and an [**expression**](#expression).
The syntax for defining them looks like this:
```
func $id($params...) $body
```
Return types and parameter types are not specified.
Calling functions have a similar syntax to other languages:
```
$id($params...)
```
Function calls can be used as [expressions](#expression).

### Examples:
```
func add(a, b) => a + b
```
That can also be expressed as:
```
func add(a, b) => { 
   a + b
}
```
```
func sub5(a) => {
   a - 5
}
```