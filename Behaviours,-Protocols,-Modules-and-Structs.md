## Broad Advice
1. Any structures that get reused across modules will be put in separate modules and placed in util package.
```elixir
# In package util
# File: query.ex
 defmodule Util.Query do
	@moduledoc """
	This module defines the format of a query.
	"""
	defstruct qid: nil, src_station: nil, dst_station: nil, arrival_time: nil,
	end_time: nil
end
```
2. All concrete modules shall implement their abstract equivalent modules. For example, Station module would implement StationBehaviour module.
```elixir
# In station_behaviour.ex
defmodule Station.StationBehaviour do
	@moduledoc """
	Defines the interface of a Station.
	"""
	@callback get_timetable(pid :: pid()) :: any()
	@callback update(pid :: pid(), struct :: any()) :: any()
	@callback send_query(pid(), any()) :: any()
end
```
```elixir
# In station.ex
defmodule Station do

	@moduledoc"""
	Module that implements the interface of the Station.
	"""

        @behaviour Station.StationBehaviour
        ...
end
```
3. Any struct that is used only by the functions of one module gets defined in that module. It is preferable to define the struct in abstract module rather than a concrete module.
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
        IO.puts("Title #{title}, price #{price}")
    end
end
```
```elixir
# In file2.ex
B.my_func(%A{})
# Title hello, price 78
```
4. Any protocol or behaviour shall be declared only in an abstract module.
```elixir
# In abstract module file
defmodule A do
    defprotocol Size do
        def size(arg)
    end
    @callback print(string :: String.t) :: nil
end
```
```elixir
# In concrete module file
defmodule B do
    @behaviour A
    defimpl A.Size, for: List do
        def size(arg), do: length(arg)
    end
    @impl true
    def print(string), do: IO.puts(string)
end
B.print("Hello") #Hello
A.Size.size([1,2,3]) #3
```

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
