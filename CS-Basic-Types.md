## Booleans
Supports ```true``` and ```false``` as booleans.

To check whether a variable contains a boolean value we can use the is_boolean/1 function.
```elixir
a = true
is_boolean(a) #gives true
```

## Atoms
An atom is a constant whose name is its own value. Some of the examples are given below-

```:hello``` ```:false``` ```:true``` ```:ok```
Atoms are commonly used to tag variables and messages, which can later be retrieved using pattern matching.

For example, we write a function that may fail depending on the status of connection to a server, or any other reason.
A very frequent usage is to return a tuple ```{:ok, value}``` in case of success and ```{:error, reason}``` in case of error.

However, the number of atoms that can be created is limited to 1,048,576, and it's not garbage collected. Hence dynamic generation of atoms is highly discouraged. To check the number of atoms currently being used and the hard limit on the number of atoms that can be defined we can use the following functions-
```elixir
:erlang.system_info(:atom_limit) #1048576
:erlang.system_info(:atom_count) #10065
```
For more information refer to [genserver docs](https://elixir-lang.org/getting-started/mix-otp/genserver.html) on why dynamic generation of atoms is not recommended.

## Lists

We use sqaure brackets to define lists, and it can contain more than one type of elements.

```[1, 2, :chemical, "laptop"]```

For finding out the head and the tail of the list we can use the following functions- 

```elixir
list = [1, 2, :chemical, "laptop"]
hd(list) # 1
tl(list) # [2, :chemical, "laptop"]
```
hd/1 returns the first element present in the list and tl/1 returns a list of the remaining elements (can be a list of one element).

```elixir
list = [1, 2]
hd(list) # 1
tl(list) # [2]
```
Please note, lists in elixir are implemented like linked lists, therefore, accessing a list is comparatively slow, whereas, insertion is fast. To check out the details regarding the implementation of lists, click [Lists](http://elixir-lang.github.io/getting-started/basic-types.html#linked-lists).

## Tuples

Elixir uses curly brackets to define tuples, and like lists it can contain more than one type of elements.
```{:foreign, "affair"}``` 
A common usage of tuples is to find whether an operation was successful or not using ```{:ok, value}``` and ```{:error, message}```.  
Some functions to work with tuples are as follows- 
```elixir
tuple = {:foreign, "affair"}
put_elem(tuple, 1, :state) #{:foreign, :state}
elem(tuple, 1) #affair
tuple_size(tuple) #2
```
More information about other functions available for tuples can be found in the hex docs for tuples [Tuples](https://hexdocs.pm/elixir/Tuple.html).

Unlike lists, tuples are stored contiguously in memory. This means getting the tuple size or accessing an element by index is fast. However, updating or adding elements to tuples is expensive because it requires creating a new tuple in memory.

## String

Strings in Elixir are encoded in UTF-8 which consists of 66536 code points, therefore, it can contain symbols like ‘ö’, ‘ł’. They are represented internally as binaries, which are a sequence of bytes. We can learn more on binaries in the next topic.

```elixir
str = "Paper"
is_binary(str) #true
```
To print a string to console we can use the ```IO.puts(str)``` function. Elixir also supports string interpolation (to use a variable in a string, when writing it, wrap it with curly braces and prepend the curly braces with a ‘#’ sign). 
```elixir
x = "Empty"
y = "Room #{x}"
IO.puts(y) #Room Empty
```

String concatenation is done using the ```<>``` operator. Some of the other functions used to manipulate Strings are given below-

```elixir
str = "the French Class is going on."
String.length(str) #29
String.reverse(str) #".no gniog si ssalC hcnerF eht"
String.at(str, 2) #"e"
String.capitalize(str) #"The french class is going on."
String.downcase(str) #"the french class is going on."
String.first(str) #"t"
String.last(str) #"."
String.upcase(str) #"THE FRENCH CLASS IS GOING ON."
```
More information about Strings in elixir can be found out at [Strings](https://hexdocs.pm/elixir/String.html).
