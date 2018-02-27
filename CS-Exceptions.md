## Errors
Errors (or exceptions) are used when exceptional things happen in the code. 
```elixir
:foo + 1
** (ArithmeticError) bad argument in arithmetic expression
     :erlang.+(:foo, 1)
```
An error can also be raised any time by using ```raise```, however by default it raises a ```RuntimeError```.
```elixir
raise("error to be raised")
** (RuntimeError) error to be raised
raise(ArgumentError, message: "invalid arguments")
** (ArgumentError) invalid arguments
```
We can define our own errors by creating a module and using ```defexception```.
```elixir
defmodule ErrorToBeRaised do #The error will have the same name as the module it's defined in.
    defexception message: "We are going to raise this error"
end

raise(ErrorToBeRaised) #Raises error with default message
** (ErrorToBeRaised) We are going to raise this error

raise ErrorToBeRaised, message: "custom message" #Raises error with custom message
** (ErrorToBeRaised) custom message
```
Errors can be rescued using the ```try/rescue``` construct.
```elixir
err = try do
    raise("oops")
rescue
    e in RuntimeError -> e
end
IO.puts(err.message) #oops
```
```elixir
err = try do
    1+ "Hello"
rescue
    RuntimeError -> "Runtime Error is raised"
    ArithmeticError -> "Arithmetic Error is raised"
end
IO.puts(err) # Arithmetic Error is raised
```
However, Elixir developers rarely use ```try/rescue``` construct. Instead, in the case of handling multiple outcomes of an operation, pattern matching is used. For example, let's say we want to read the contents of a file, Elixir provides ```File.read/1``` function which returns a tuple and then pattern matching can be done on that tuple by using the ```case``` construct.
```elixir
File.read("hello") #{:error, :enoent}
File.write("hello", "world") #:ok
File.read("hello") #{:ok, "world"}

case File.read("hello") do
   {:ok, body}      -> IO.puts("Success: #{body}")
   {:error, reason} -> IO.puts("Error: #{reason}")
end
```
## Throws
In Elixir, a value can be thrown(```throw```) and later be caught(```catch```). The ```throw```  mechanism gives us the ability to exit execution with a specific value which we can ```catch``` and use.
```elixir
#A program which stops as soon as the value of x == 5
try do
  for x <- 0..10 do
    if x == 5, do: throw(x)
    IO.puts(x)
  end
catch
  x -> "Caught: #{x}"
end
# Output
# 0
# 1
# 2
# 3
# 4
# "Caught: 5"
```
However, ```throw/catch``` are quite uncommon and typically exist as stopgaps when libraries fail to provide adequate APIs. For example, let’s imagine the ```Enum``` module did not provide any API for finding a value and that we needed to find the first multiple of 13 in a list of numbers: 
```elixir
# An Elixir program which gives the first multiple of 13 in a range
val = try do
   Enum.each(20..100, fn(x) ->
      if rem(x, 13) == 0, do: throw(x)
   end)
   "Got nothing"
catch
   x -> "Got #{x}"
end
IO.puts(val) #26
```
However, ```Enum``` does provide a proper API-
```elixir
Enum.find(20..100, &(rem(&1, 13) == 0))
#26
```
## After
Sometimes it’s necessary to ensure that a resource is cleaned up after some action that could potentially raise an error.
This is especially helpful when we are working with the File system.
```elixir
{:ok, file} = File.open("filename", [:write])
try do
    IO.write(file, "things to be written in the file")
    raise("error message")
after
    File.close(file)
end
** (RuntimeError) error message
```
The ```after``` clause will be executed regardless of whether or not the try block succeeds.