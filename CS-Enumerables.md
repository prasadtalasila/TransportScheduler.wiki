"Enumerated" means to count off the members of a set/collection/category one by one. Some examples of enumerable data structures are lists, ranges and maps.
```elixir
Enum.map([1, 2, 3], fn x -> x * 2 end) # Lists
# [2, 4, 6]
Enum.map(%{1 => 2, 3 => 4}, fn {k, v} -> k * v end) # Maps
#[2, 12]
Enum.map(1..3, fn x -> x * 2 end) # Ranges
# [2, 4, 6]
```
Elixir provides the [Enum module](https://hexdocs.pm/elixir/Enum.html) to work with enumerables.
Some commonly used functions are given below, the examples have made use of lists as the enumerable data structure, however, the same is applicable for ranges and maps as well.
* all? When we use the all function, the entire collection must evaluate to true otherwise false is returned.
```elixir
res = Enum.all?([1, 2, 3, 4], fn(s) -> rem(s,2) ==1 end)
# false
```
* any? returns true if any element of the collection evaluates to true.
```elixir
res = Enum.any?([1, 2, 3, 4], fn(s) -> rem(s, 2) ==1 end)
# true
```
* chunk function divides our collection into small chunks of size provided as the second argument.
```elixir
res = Enum.chunk([1, 2, 3 ,4, 5, 6], 2)
# [[1, 2], [3, 4], [5, 6]]
```
* each function iterates over a collection without producing a new value 
```elixir
Enum.each([“Hello”, “every”, “one”], fn(s) -> IO.puts(s) end)
# Hello
# every
# one
```
* To apply our function to each item and produce a new collection we use the map function.
```elixir
res = Enum.map([1, 2, 3, 4], fn(a) -> a*2 end)
# [2, 4, 6, 8]
```
* The reduce function helps us reduce our enumerable to a single value. To do this, we supply an optional accumulator to be passed into our function.
```elixir
res = Enum.reduce([1, 2, 3, 4], 5, fn(x, accum) -> x+accum end) 
# 15
```
* The uniq function removes duplicates from our collection and returns only the set of elements in the collection.
```elixir
res = Enum.uniq([1, 2, 2, 3, 3, 4, 4, 4, 4, 5, 5])
# [1, 2, 3, 4, 5]
```
* The uniq_by function enumerates the enumerable, by removing the elements for which function fun returned duplicate items. The function maps every element to a term. Two elements are considered duplicates if the return value of function is equal for both of them. The first occurrence of each element is kept.
```elixir
a = Enum.uniq_by([{1, :x}, {2, :y}, {1, :z}], fn {x, _} -> x end)
# [{1, :x}, {2, :y}]

b = Enum.uniq_by([a: {:tea, 2}, b: {:tea, 2}, c: {:coffee, 1}], fn {_, y} -> y end)
# [a: {:tea, 2}, c: {:coffee, 1}]

c = Enum.uniq_by([1,2,3,4,5,6,7,8,9,10], fn(x) -> rem(x,5) end)
# [1, 2, 3, 4, 5]
```
* The sort function sorts the enumerable according to Erlang’s term ordering ([Erlang Ordering](https://github.com/prasadtalasila/TransportScheduler/wiki/CS-Basic-Operators#comparison-operators)). It uses merge sort algorithm.
```elixir
res = Enum.sort ([:atom, 3, 6, 1 ,2, "Hello"])
# [1, 2, 3, 6, :atom, "Hello"]
```
* This function is used to sort the enumerable using the given function. This also uses the merge sort algorithm.
```elixir
a = Enum.sort([1, 2, 3], &(&1 >= &2))
# [3, 2, 1]

b = Enum.sort ["some", "kind", "of", "monster"], &(byte_size(&1) <= byte_size(&2))
# ["of", "some", "kind", "monster"]
```
**Note**: All the functions in the ```Enum``` module are eager. This means that when performing multiple operations with ```Enum```, each operation is going to generate an intermediate list until we reach the result-
```elixir
Enum.sum(Enum.filter(Enum.map(1..100000, &(&1 * 3)), fn(x) -> rem(x,2)!=0 end))
# 7500000000
# OR using the pipe operator
1..100000 
|> Enum.map(&(&1 * 3)) 
|> Enum.filter(fn(x) -> rem(x,2)!=0 end) 
|> Enum.sum
# 7500000000
```
The example above has a pipeline of operations. We start with a range and then multiply each element in the range by 3. This first operation will now create and return a list with 100_000 items. Then we keep all odd elements from the list, generating a new list, now with 50_000 items, and then we sum all entries.