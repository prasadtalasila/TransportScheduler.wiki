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
We can have generic ```size``` protocol for all data structures as follows-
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