# What is Polymorphism?
"Poly" means "many" and "morph" means "form". Polymorphism is the ability in programming to present the same interface for differing underlying forms. 

# Protocols?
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

```elixir
#Defining the protocol to check whether the argument is blank
defprotocol Blank do
   def blank?(arg)
end

#Implementing the protocol for lists
defimpl Blank, for: List do
   def blank?([]), do: true
   def blank?(_), do: false
end

#Implementing the protocol for strings
defimpl Blank, for: BitString do
   def blank?(""), do: true
   def blank?(_), do: false
end

#Implementing the protocol for maps
defimpl Blank, for: Map do
   def blank?(map), do: map_size(map) == 0
end

IO.puts(Blank.blank? [])
IO.puts(Blank.blank? [12])
IO.puts(Blank.blank? [:true, "Hello"])
IO.puts(Blank.blank? "")
IO.puts(Blank.blank? "Hi")
IO.puts(Blank.blank? %{})
IO.puts(Blank.blank? %{:name => "Prateek", 2 => :Press})

#true
#false
#true
#false
#true
#false
```
# Behaviour?
Behaviours provide a way to 
* Define a set of functions that have to be implemented by a module.
* Ensure that a module implements all the function in that set.
Behaviours are similar to interfaces in object oriented languages like Java, that is, they are a set of function signatures that a module has to implement.
@callback directive is used to list the functions that adopting modules will need to define. 
It also specifies the no. of arguments, their types and return values. 
@behaviour module_name for adopting a behaviour

Behaviour is a typeless plug-in mechanism where we explicitly pass the name of the module whose functions we want to call.
"A behaviour is a way to say: give me a module as argument and I will invoke the following callbacks on it, with these arguments and so on."-José Valim
```elixir
defmodule GreetBehaviour5 do
   @callback say_hello(name :: String.t) :: nil
   @callback say_bye(name :: String.t) :: nil
end

defmodule LabBehaviour do
   @callback say_lab(name :: String.t) :: nil
   @callback say_over(name :: String.t) :: nil
end

defmodule EnglishGreet4 do
   @behaviour GreetBehaviour5
   @behaviour LabBehaviour
   def say_lab(name), do: IO.puts("Lab behaviour " <> name)
   def say_over(name), do: IO.puts("Lab over #{inspect name}")
   def say_hello(name), do: IO.puts("Hello " <> name)
   def say_bye(name), do: IO.puts("Goodbye, " <> name)
end


EnglishGreet4.say_hello("Surya")
EnglishGreet4.say_bye("Surya")
EnglishGreet4.say_lab("Surya")
EnglishGreet4.say_over({1,23,4})

#We have to define all the functions implemented in the behaviour for all the child modules
```
