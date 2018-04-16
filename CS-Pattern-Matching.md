## Match Operator
In Elixir, the ```=``` operator is actually the match operator as can be seen below- 
```elixir
x = 1
x #1
1 = x #1
2 = x
** (MatchError) no match of right hand side value: 1
```
Notice that ```1 = x``` is a valid expression, and it matched because both the left and right side are equal to 1. When the sides do not match, a MatchError is raised.

However a variable can only be assigned on the left side of ```=```.
```elixir
1 = unknown
** (CompileError) iex:1: undefined function unknown/0
```
## Pattern Matching
The match operator is also used to destructure more complex data types, for example, 
```elixir
{a, b, c} = {:down, “to”, false}
a #:down
b #"to"
c #false
```
A pattern match will result in an error if the sides can't be matched. 
```elixir
{a, b, c} = {:hello, "world"} #different sizes
** (MatchError) no match of right hand side value: {:hello, "world"}

{a, b, c} = [:hello, "world", 42] #different types
** (MatchError) no match of right hand side value: [:hello, "world", 42]
```
Lists also support matching on its own head and tail.
```elixir
[head | tail] = [1, 2, 3]
[1, 2, 3]
head #1
tail #[2, 3]
```
The ```[head | tail]``` format can also be used for prepending items to a list.
```elixir
list = [1, 2, 3] #[1, 2, 3]
[0 | list] #[0, 1, 2, 3]
```
## Pin Operator
Since variables can be rebound in Elixir, we use the pin operator `^` whenever we want to pattern match against an existing variable's value rather than rebinding the variable.
```elixir
x = 1 #1
^x = 2
** (MatchError) no match of right hand side value: 2
```
```elixir
x = 1
{y, ^x} = {2, 1} #{2, 1}
# y gets bound to 2.
{y, ^x} = {2, 2}
** (MatchError) no match of right hand side value: {2, 2}
# However, x doesn't get bound to 2, and the value of x is used for pattern matching
```