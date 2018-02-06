## Basic Arithmetic
```+```, ```-```, ```*``` work as expected. However, the ```/``` operator always returns a float.
```elixir
a = 4
b = 5
a + b # 9
a - b # -1
a * b # 20
a / b # 0.8
```
For integer division and getting the remainder we can use the div/2 and the rem/2 functions.

```elixir
a = 4
b = 5
div(a, b) # 0
rem(a, b) # 4
```
## Lists and Strings
For concatenation of strings we can use the ```<>``` operator.
```elixir
str = "foo" <> "bar"
IO.puts(str) # foobar
```

For manipulating lists we use the ```++``` and ```--``` operators.
```elixir
list = [1, 2, 3]
list ++ [4, 5, 6] # [1, 2, 3, 4, 5, 6]
list -- [2] #[1, 3]
```
## Boolean Operators
Elixir provides three boolean operators: ```or```, ```and``` and ```not```.  These operators are strict in the sense that they expect a boolean (```true``` or ```false```) as their first argument:
```elixir
true and true #true
false or is_atom(:example) #true
```
Providing a non-boolean will raise an exception:
```elixir
1 and true
** (BadBooleanError) expected a boolean on left-side of "and", got: 1
```
```or``` and ```and``` are short-circuit operators. They only execute the right side if the left side is not enough to determine the result:
```elixir
false and raise("This error will never be raised") #false
true or raise("This error will never be raised") #true
```
Please note that it is not necessary for the 2nd operand in the case of ```and``` and ```or``` to be of boolean type. All values except ```false``` and ```nil``` are considered as true.
```elixir
true and nil # nil
true and false # false
true and 20 # 20
false and 20 # false (short circuiting)
```
Elixir also provides ```||```, ```&&``` and ```!``` which accepts arguments of any type and hence are not strict. For these operators, all values except ```false``` and ```nil``` evaluate to ```true```.
```elixir
# or
1 || true #1
false || 11 #11

# and
nil && 13 #nil
true && 17 #17

# !
!true #false
!1 #false
!nil #true
```
In this case, both operands need not be of boolean type.
```elixir
1 && 0 # 0
2 && -1 # -1
false && -1 # false (short circuiting)
true or 1 # true (short circuiting)
```
As a rule of thumb, use ```and```, ```or``` and ```not``` when you are expecting booleans. If any of the arguments are non-boolean, use ```&&```, ```||``` and ```!```.
## Comparison Operators
Elixir also provides ```==```, ```!=```, ```===```, ```!==```, ```<=```, ```>=```, ```<``` and ```>``` as comparison operators:
```elixir
1 == 1 #true
1 != 2 #true
1 < 2 #true
```
The difference between ```==``` and ```===``` is that the latter is more strict when comparing integers and floats:
```elixir
1 == 1.0 #true
1 === 1.0 #false
```
In elixir we can compare two different data types.
The reason we can compare different data types is pragmatism. Sorting algorithms don’t need to worry about different data types in order to sort. The overall sorting order is defined below:

```number < atom < reference < function < port < pid < tuple < map < list < bitstring```
```elixir
1 < :atom #true
```
