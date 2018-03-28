## if statement
An if statement consists of a boolean expression followed by a do – end block. Code in if statement executes only if boolean condition evaluates to true.
```elixir
#if
a = true
if a === true do
   IO.puts("Variable a is true!")
   IO.puts("So this code block is executed")
end
IO.puts("Outside the if statement")
#Variable a is true!
#So this code block is executed
#Outside the if statement
```
**NOTE:** Having return statements inside control structures must be avoided, as is illustrated by the following example.
```elixir
a = 1
defmodule Check do
    def check(a) do
	if a == 1 do
	    s = "hello"
	    b = s <> "match"
	else
	    s = "hello"
	    b = s
	end
	b
    end
end
IO.puts(Check.check(a))
```
The above method raises a warning -
```elixir
the variable "b" is unsafe as it has been set inside one of: case, cond, receive, if, and, or, &&, ||. Please explicitly return the variable value instead. For example:

    case integer do
      1 -> atom = :one
      2 -> atom = :two
    end

should be written as

    atom =
      case integer do
        1 -> :one
        2 -> :two
      end
```
Instead, we could adopt the following approach to deal with such cases.
```elixir
a = 1
defmodule Check do
    def check(a) do
	b =
	if a == 1 do
	    s = "hello"
	    s <> "match"
	else
	    s = "hello"
	    s
	end
	b
    end
end
IO.puts(Check.check(a))
# hellomatch
```
The above approach is also valid for if..else, cond and case as well.

## if..else statement
An if statement can be followed by an optional else statement, which executes when the boolean expression is false.
```elixir
#if else
a = false
if a === true do
   IO.puts("Variable a is true!")
else
   IO.puts("Variable a is false!")
end
IO.puts("Outside the if statement")
#Variable a is false! 
#Outside the if statement
```
## unless statement
An unless statement has the same body as an if statement. The code within unless statement executes ony when the condition specified is false.
```elixir
#unless
a = false
unless a === true do
   IO.puts("Condition is not satisfied")
   IO.puts("So this code block is executed")
end
IO.puts("Outside the unless statement")
#Condition is not satisfied
#So this code block is executed
#Outside the unless statement
```
## unless..else statement 
An unless..else statement has the same body as an if..else statement. The code within unless statement executes only when the condition specified is false.
```elixir
#unless else
a = false
unless a === false do
   IO.puts("Condition is not satisfied")
else
   IO.puts("Condition was satisfied!")
end
IO.puts("Outside the unless statement")
#Condition was satisfied!
#Outside the unless statement
```
## cond
A cond statement is used where we want to execute code on basis of several conditions. It kind of works like an if..else if..else construct.
```elixir
#cond
guess = 46
cond do
   guess == 10 -> IO.puts("You guessed 10!")
   guess == 46 -> IO.puts("You guessed 46!")
   guess == 42 -> IO.puts("You guessed 42!")
   true        -> IO.puts("I give up.")
end
#You guessed 46!
```
## case
Case statement can be considered as a replacement for switch statement. Case takes a variable and applies pattern matching to it with different cases. If any case matches, Elixir executes code associated with that case and exits case statement.
```elixir
#case
case {1, 2, 3} do
  {4, 5, 6} ->
    "This clause won't match"
  {1, x, 3} ->
    "This clause will match and bind x to 2 in this clause"
  _ ->
    "This clause would match any value"
end
# This clause will match and bind x to 2 in this clause
```
Clauses also allow extra conditions to be specified via guards:
```elixir
case {1, 2, 3} do
  {1, x, 3} when x > 0 ->
    "Will match"
  _ ->
    "Would match, if guard condition were not satisfied"
end
# Will match
```
**NOTE**: We use ```if``` with one condition and a possible ```else```, that's it. We use the ```cond``` statement when we have more than one condition and an ```if``` statement isn't enough, by the end, the ```case``` statement is used when you want to pattern match some data. 
