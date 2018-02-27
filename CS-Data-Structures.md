Now we discuss some associative data structures, i.e. data structures that are able to associate a certain value (or multiple values) to a key.

## Keyword Lists
It is a list of 2-item tuples which represent key-value. Keyword lists have the following characteristics-
* Keys must be atoms.
* Keys are ordered, as specified by the developer.
* Keys can be given more than once.

Elixir also supports a special syntax for defining keyword lists as  ```[key: value]``` apart from ```[{:key, value}]```, however, underneath it maps to the same list of tuples as above.
```elixir
list = [{:a, 1}, {:b, 2}] #[a: 1, b: 2]
list == [a: 1, b: 2] #true
```
Since keyword lists are lists, we can use all operations available to lists. For example, we can use ++ to add new values to a keyword list-
```elixir
list == [a: 1, b: 2]
list ++ [c: 3] #[a: 1, b: 2, c: 3]
[a: 0] ++ list #[a: 0, a: 1, b: 2]
```
Note that values added to the front are the ones fetched on lookup-
```elixir
new_list = [a: 0] ++ list #[a: 0, a: 1, b: 2]
new_list[:a] #0
```
As we can see in the above example, duplicate keys are allowed in keyword lists. For accessing the values of the later duplicate keys we can make use of the Keyword module.
```elixir
list = [hello: 2, hello: 4, bag: 5]
Keyword.get_values(list, :hello)
```
Keyword lists are lightweight and have a simple structure underneath them.
```list_name[:key]``` for access.

Keyword lists are used in the default mechanism for passing options to functions in Elixir.
```elixir
if false, do: "gets executed when true", else: "gets executed when false"

if(false, [do: "gets executed when true", else: "gets executed when false"])

if(false, [{:do, "gets executed when true"}, {:else, "gets executed when false"}])
```
For more functions to work with keyword lists, please refer to [Keyword Module](https://hexdocs.pm/elixir/Keyword.html).
## Maps
A map is created using the ```%{}``` syntax.
```elixir
map = %{:a => 1, 2 => :b} #%{2 => :b, :a => 1}
map[:a] #1 For accessing the value of a key
map[2] #:b
map[:c] #nil
# For updating a value
%{map | :a=>56} # %{2 => :b, :a => 56}
```
Maps allow any value as a key and Maps's keys do not follow any ordering. 

Maps are really useful with pattern matching. When a map is used in a pattern, it will always match on a subset of the given value-
```elixir
map = %{:a => 1, 2 => :b} # %{2 => :b, :a => 1}
%{:a => a} = map
a #1
%{:c => c} = map
** (MatchError) no match of right hand side value: %{2 => :b, :a => 1}
```
As shown above, a map matches as long as the keys in the pattern exist in the given map. Therefore, an empty map matches all maps.
```elixir
%{} = %{:a => 1, 2 => :b} # %{2 => :b, :a => 1}
```
If the keys of the map are atoms then the values corresponding to the atom keys can also be accessed as follows-
```elixir
map = %{:a => 1, 2 => :b} # %{2 => :b, :a => 1}
map.a #1
map.c
** (KeyError) key :c not found in: %{2 => :b, :a => 1}
```
Note: For further comparison between the two data structures against various operations, please refer to the table below-

| Operation | Keyword List | Map/Struct | Stack (Implemented as a list) | Tuple |
| --- | --- | --- | --- | --- |
| Duplicate keys | Yes | No | - | - |
| Ordered | Yes | No | no | no |
| Pattern Matching | Yes | Yes | yes | yes |
| Insert | O(n) | O(log n) | O(1) | O(n) |
| Access / Read | O(n) | O(log n) | O(1) | O(1) |

Note : The pattern matching in reference to a stack mostly refers to a pattern match to obtain the top of the stack (head of the linked list).


### Summary Advice
1. For any data structure that requires frequent modifications, use maps.
1. Since structs are maps underneath, any well-defined map must be defined as a struct.
1. All LIFO (stack-like) structures should be implemented using lists.
1. Prefer maps over tuples.
1. Don't use keyword lists.
