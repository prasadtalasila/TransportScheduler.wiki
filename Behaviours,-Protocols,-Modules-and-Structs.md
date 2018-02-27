## Broad Advice
1. Any structures that get reused across modules will be put in separate modules and placed in util package.
1. All concrete modules shall implement their abstract equivalent modules. For example, Station module would implement StationBehaviour module.
1. Any struct that is used only by the functions of one module gets defined in that module. It is preferable to define the struct in abstract module rather than a concrete module.
1. Any protocol or behaviour shall be declared only in an abstract module.


## Interaction among behaviours, protocols, modules and structs
Elixir allows having structs, behaviours and protocols within the same module if the need arises, as shown below - 
```elixir
defmodule First do
    @callback say_hello(name :: String.t) :: nil
    defprotocol Empty do
        def empty?(arg)
    end
    defstruct name: "John", age: 27
end
defmodule Second do
    @behaviour First
    
    @impl First
    def say_hello(name), do: IO.puts("Hello " <> name)

    defimpl First.Empty, for: List do
        def empty?([]), do: true
        def empty?(_), do: false
    end
    default_name = %First{}
    IO.puts(default_name.name)
end
IO.puts(First.Empty.empty? [])
IO.puts(First.Empty.empty? [12])
Second.say_hello("User")
# John
# true
# false
# Hello User
```
An example illustrating point 3. of the Broad Advice is given below-
```elixir
# In file1.ex
defmodule A do       
    defstruct title: "hello", price: 78
    @callback my_func(var :: %A{}) :: nil
end

defmodule B do
    @behaviour A
    @impl true
    def my_func(%A{title: title, price: price}) do
        IO.puts "Title #{title}, price #{price}"
    end
end
```
```elixir
# In file2.ex
B.my_func(%A{})
# Title hello, price 78
```