In Elixir we group several functions into modules. In order to create out own modules in Elixir, we use ```defmodule```.
```elixir
defmodule Math do
  def sum(a, b) do
    a + b
  end
end
Math.sum(1, 2) # 3
```
## alias
The ```alias``` directive allows us to set up aliases for any given module name. For example, ```alias Foo.Bar, as: Bar```
```elixir
String.length("bottle") # 6

Str.length("bottle")
** (UndefinedFunctionError) function Str.length/1 is undefined (module Str is not available)
    Str.length("bottle")

alias String, as: Str
Str.length("bottle") # 6
```
Aliases must start with a capital letter, and they are valid only within the lexical scope they are defined in.
```elixir
alias String, as: str
** (CompileError) iex:39: undefined function str/0
    (stdlib) lists.erl:1354: :lists.mapfoldl/3
    (stdlib) lists.erl:1355: :lists.mapfoldl/3
```
## require
```require``` instructs the compiler to load the specified module before compiling the containing module. However, this is only necessary if we want to reference macros from the specified module. Since macros are expanded at compile time, we need to guarantee that its module and implementation are available during compilation.
```elixir
Integer.is_odd(3)
** (UndefinedFunctionError) function Integer.is_odd/1 is undefined or private.

require Integer
Integer.is_odd(3) #true
```
Like the alias directive, require is also lexically scoped.
## import
We use ```import``` directive to easily access functions or macros from other modules without using the fully-qualified name.
```elixir
import List, only: [duplicate: 2]
duplicate(:ok, 3) #[:ok, :ok, :ok]
```
Although ```:only``` is optional, its usage is recommended in order to avoid importing all the functions of a given module inside the namespace. ```:except``` could also be given as an option in order to import everything in a module except a list of functions.

import also supports ```:macros``` and ```:functions``` to be given to ```:only```. For example, to import all macros, one could write-
```elixir
import Integer, only: :macros
```
Or to import all functions, you could write-
```elixir
import Integer, only: :functions
```
```import``` is also lexically scoped. Also note that importing a module automatically requires it.

Also note that, if you import (say)```Integer```, you can directly call ```is_odd```, you don't need the fully qualified name i.e., ```Integer.is_odd```. However, if you require (say) ```Integer```, the compiler will make sure that the module and its implementation are available during compile time. But, for using ```is_odd``` we would still require the fully qualified name i.e., ```Integer.is_odd```.
## Module nesting
Elixir supports nesting of modules, which solves the purpose of maintaining a hierarchy.
```elixir
defmodule Foo do
  defmodule Bar do
  end
end
```
The above example defines two modules - ```Foo``` and ```Foo.Bar```. In Elixir, we don't necessarily have to define the ```Foo``` module before being able to define the ```Foo.Bar``` module. Therefore, we can define ```Foo.Bar.Baz``` without defining ```Foo``` or ```Foo.Bar``` first.
```elixir
defmodule Calculator do 

	defmodule Addition do
		def calc(a, b) do
			a + b
		end
	end

	defmodule Subtraction do
		def calc(a, b) do
			a - b
		end
	end

	defmodule Multiplication do
		def calc(a, b) do
			a * b
		end
	end

	defmodule Division do
		def calc(a, b) do
			a / b
		end
	end
	
	#IO.puts Addition.calc(4, 5) # 9
	#IO.puts Subtraction.calc(4, 5) # -1
	#IO.puts Multiplication.calc(4, 5) # 20
	#IO.puts Division.calc(4, 5) # 0.8
	
end
IO.puts Calculator.Addition.calc(4, 5) # 9
IO.puts Calculator.Subtraction.calc(4, 5) # -1
IO.puts Calculator.Multiplication.calc(4, 5) # 20
IO.puts Calculator.Division.calc(4, 5) # 0.8
```
To ```import```, use the fully qualified name or use the fully qualified while calling the functions.
```elixir
import Calculator.Addition
calc(4, 5) # 9
```
## Module attributes
Module attributes are often used as constants.
```elixir
defmodule MyServer do
  @initial_state %{host: "127.0.0.1", port: 3456}
  IO.inspect @initial_state
end
```
Please note that unlike Erlang, user defined attributes are not stored in the module by default. The value exists only during compilation time.

Module attributes can also be read inside functions:
```elixir
defmodule First do
    @var %{name: "User"}
    def print_1, do: IO.puts(inspect @var)
    @var "Hello"
    def print_2, do: IO.puts(@var)
end
First.print_1() # %{name: "User"}
First.print_2() # Hello
```
Every time an attribute is read inside a function, a snapshot of its current value is taken. In other words, the value is read at compilation time and not at runtime.

### Function Order in Modules
The top-down rule must be applied to layout the functions of an Elixir module. The order of specification is: 

* public functions
* handle call and cast 
* private functions.

**Note** : Please refer to [CS_Structs](https://github.com/prasadtalasila/TransportScheduler/wiki/CS-Structs) for the use of dependency struct in the application and what problems we face if we simply make use of `require`.