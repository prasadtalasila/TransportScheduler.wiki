Protocols are just a simple way to achieve polymorphism. Protocols are type/data based polymorphism. They allow the defining of a series of functions which can go on to be implemented by any data type and then used generically.

It’s possible to implement protocols for all Elixir data types
* Atom
* BitString 
* Float 
* Function 
* Integer 
* List 
* Map 
* PID 
* Port 
* Reference 
* Tuple
* Record
* Any

The type `Any` is a catchall, allowing to match an implementation with any type. It is advisable to put implementations for specific types before an implementation for `Any`.

Let's have generic ```size``` protocol for all data structures as follows-
```elixir
# Calculates the size (and not the length!) of a data structure
defprotocol Size do
  def size(data)
end

#implementing the protocol for bitstrings
defimpl Size, for: BitString do
  def size(string), do: byte_size(string)
end

#implementing the protocol for maps
defimpl Size, for: Map do
  def size(map), do: map_size(map)
end

#implementing the protocol for tuples
defimpl Size, for: Tuple do
  def size(tuple), do: tuple_size(tuple)
end

Size.size("foo") #3
Size.size({:ok, "hello"}) #2
Size.size(%{label: "some label"}) #1
```
The ```Size``` protocol expects a function called ```size``` that receives one argument to be implemented. 

Elixir also comes with the following Built-In Protocols-
* Enumerable and Collectable
* Inspect
* List.Chars
* String.Chars

Let's look at the Built-in Protocol Inspect as an example:
### Inspect
The `Inspect` protocol is responsible for converting any Elixir data structure into an algebra document. 
Inspection is done using the functions available in [Inspect.Algebra](https://hexdocs.pm/elixir/Inspect.Algebra.html#content).

Here are a few examples-
```elixir
IO.puts(inspect [1, 2, 3])
# [1, 2, 3]
IO.puts(inspect %{:a => 1, 2 => :b})
# %{2 => :b, :a => 1}
```

## Modules and Protocols
Elixir also allows us to define protocols and provide its implementation in different modules (Caution: Fully qualified name must be used during the implementation of the protocol). 
```elixir
defmodule First do
    defprotocol Empty do
        def empty?(arg)
    end
end

defmodule Second do
    defimpl First.Empty, for: List do #Note the usage of the fully qualified name of the protocol
	   def empty?([]), do: true
	   def empty?(_), do: false
    end
end

IO.puts(First.Empty.empty? []) # true
IO.puts(First.Empty.empty? [12]) # false
```


