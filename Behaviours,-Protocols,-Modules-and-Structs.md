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
