## Anonymous Functions
We can create an anonymous function using the keyword ```fn```. 
```elixir
# Function to calculate the velocity of a falling object
fall_velocity = fn(distance) -> :math.sqrt(2 * 9.8 * distance) end
fall_velocity.(20) #19.79898987322333

# Function to convert metres per second to kilometres per hour
mps_to_kph = fn(mps) -> 3.6 * mps end

mps_to_kph.(fall_velocity.(2000)) # Nesting of functional calls
# 712.76363543604
```
This binds the variable ```fall_velocity``` to a function that takes an argument of distance. A period is required between the variable name and the argument when you call a function that is stored in a variable.
#### Capture Operator
Elixir provides another way for defining anonymous functions using the ```&``` (capture) operator. Instead of ```fn``` we use ```&``` and instead of naming the parameters, we use numbers like &1 and &2.
Therefore, the above program can be written as-
```elixir
fall_velocity = &(:math.sqrt(2 * 9.8 * &1))
fall_velocity.(20) #19.79898987322333
```
## Named Functions
Inside a module, we can define functions with ```def``` and private functions with ```defp```. A function defined with ```def``` can be invoked from other modules while a private function can only be invoked locally.
```elixir
defmodule Math do
  def sum(a, b) do
    do_sum(a, b)
  end

  defp do_sum(a, b) do
    a + b
  end
end

IO.puts Math.sum(1, 2)    # 3
IO.puts Math.do_sum(1, 2) # ** (UndefinedFunctionError)
```
Named functions in Elixir also support default arguments.
```elixir
defmodule Concat do
  def join(a, b, sep \\ " ") do
    a <> sep <> b
  end
end

IO.puts Concat.join("Hello", "world")      # Hello world
IO.puts Concat.join("Hello", "world", "_") # Hello_world
```
Function declarations also support guards and multiple clauses. If a function has several clauses, Elixir will try each clause until it finds one that matches.
```elixir
# check whether a integer is zero or not
defmodule Math do
  def zero?(0) do
    true
  end

  def zero?(x) when is_integer(x) do
    false
  end
end

IO.puts Math.zero?(0)         # true
IO.puts Math.zero?(1)         # false
IO.puts Math.zero?([1, 2, 3]) # ** (FunctionClauseError)
IO.puts Math.zero?(0.0)       # ** (FunctionClauseError)
```
#### Recursion
Here are some examples which use recursion - 
```elixir
# implementing loops in elixir using recursion
defmodule Loops do 
    def print(n) when n==1 do #the function has different clauses
        IO.puts(“Hello World”)
    end 
    def print(n) do
        IO.puts(“Hello World”)
        print(n-1)
    end
end
```
```elixir
# finding out the factorial of a number
defmodule Math do
	def fact(res\\1, num\\6) do
		if num == 1 do
			res
		else
			new_res = res*num
			fact(new_res, num-1)
		end
	end
end
IO.puts(Math.fact(1,5)) # 120
IO.puts(Math.fact()) # 720
```
```elixir
# Printing out the elements of a list
a = ["Hey", 100, 500, :true, "People"]
defmodule Print do
	def print([]) do
	end
	def print([head|tail]) do
		IO.puts(head)
		print(tail)
	end
end
Print.print(a)
# Hey
# 100
# 500
# true
# People
```
#### Reduce and map algorithms
The process of taking a list and reducing it down to one value is known as a reduce algorithm and is central to functional programming. Here is an example to find the sum of the elements of the list.
```elixir
defmodule Sum do
  def sum_list([head | tail], accumulator) do
    sum_list(tail, head + accumulator)
  end

  def sum_list([], accumulator) do
    accumulator
  end
end
IO.puts Sum.sum_list([1, 2, 3], 0) # 6
```
The process of taking a list and mapping over it is known as a map algorithm. Here is an example which doubles each element present in the list and then prints it.
```elixir
a = [1, 2, 3, 4, 5]
defmodule Double do
  def double_each([head | tail]) do
    [head * 2 | double_each(tail)]
  end

  def double_each([]) do
    []
  end
end
a = Double.double_each(a)

defmodule Print do
	def print([]) do
	end
	def print([head|tail]) do
		IO.puts(head)
		print(tail)
	end
end
Print.print(a)
# 2
# 4
# 6
# 8
# 10
```
For details about naming conventions please refer to [Naming Conventions](https://github.com/elixir-lang/elixir/blob/master/lib/elixir/pages/Naming%20Conventions.md).