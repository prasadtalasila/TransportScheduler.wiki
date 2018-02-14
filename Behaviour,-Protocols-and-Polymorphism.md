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

## Modules and Protocols
(code snippet and explanation of protocols put in modules)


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
defmodule GreetBehaviour do
   @callback say_hello(name :: String.t) :: nil
   @callback say_bye(name :: String.t) :: nil
end

defmodule EnglishGreet do
   @behaviour GreetBehaviour
   def say_hello(name), do: IO.puts("Hello " <> name)
   def say_bye(name), do: IO.puts("Goodbye " <> name)
end

EnglishGreet.say_hello("Surya") #Hello Surya
EnglishGreet.say_bye("Surya") #Goodbye Surya

#We have to define all the functions implemented in the behaviour for all the child modules
```
We can also adopt the behaviour of more than one module as shown below-
```elixir
defmodule Library do
	@callback book_issue(name :: String.t, book_id :: number) :: nil
	@callback book_return(name :: String.t, book_id :: number) :: nil
end

defmodule Classroom do
	@callback teacher(subject :: String.t, name :: String.t) :: nil
	@callback textbook(subject :: String.t, book :: String.t) :: nil
end

defmodule Student do
	@behaviour Library
	@behaviour Classroom
	def book_issue(name, book_id), do: IO.puts("Student " <> name <> " issued book number #{book_id}")
	def book_return(name, book_id), do: IO.puts("Student " <> name <> " returned book number #{book_id}")
	def teacher(subject, name), do: IO.puts(name <> " is teaching " <> subject)
	def textbook(subject, book), do: IO.puts("The textbook for " <> subject <> " is " <> book)
end

Student.book_issue("Surya", 4569) #Student Surya issued book number 4569
Student.book_return("Kausam", 5700) #Student Kausam returned book number 5700
Student.teacher("English", "Ms. Pant") #Ms. Pant is teaching English
Student.textbook("French", "Intro to French") #The textbook for French is Intro to French
```

### Questions:
1.  Interaction of behaviors-protocols-modules-structs.