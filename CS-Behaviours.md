Sometimes you want modules to share a public API, the solution for this in Elixir is behaviours. Behaviours perform two primary roles-
* Define a set of functions that have to be implemented by a module.
* Ensure that a module implements all the function in that set.

Behaviours are similar to interfaces in object oriented languages like Java, that is, they are a set of function signatures that a module has to implement.

`@callback` directive is used to list the functions that adopting modules will need to define. It also specifies the no. of arguments, their types and return values. 

`@behaviour` module_name for adopting a behaviour.

`@impl true` or `@impl module_name` can be used to mark which functions in a given module are an implementation of a callback.

Behaviour is a typeless plug-in mechanism where we explicitly pass the name of the module whose functions we want to call.

"A behaviour is a way to say: give me a module as argument and I will invoke the following callbacks on it, with these arguments and so on."-José Valim

Let's consider the following example - 
```elixir
defmodule Sckt do
  @callback init(opts :: String.t) :: String.t
  @callback call(conn :: String.t, opts :: String.t) :: String.t
end

defmodule MyApp do
  @behaviour Plug

  @impl true
  def init(_opts) do
    opts
  end

  @impl Sckt  #if we want to explicitly document which behaviour defines the callback being implemented
  def call(conn, _opts) do
    conn
  end
end
```
Let's assume both `init/1` and `call/2` are to be implemented if we adopt the behaviour of `Sckt`, however, as more and more functions are added to the `MyApp` module, it becomes increasingly harder to know the purposes of the `init/1` and `call/2` functions, i.e., for an unfamiliar developer it is difficult to know whether those functions are part of the `MyApp` API or are they implementations of a given callback?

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
        
        @impl Library
	def book_issue(name, book_id), do: IO.puts("Student " <> name <> " issued book number #{book_id}")
	
        @impl Library
        def book_return(name, book_id), do: IO.puts("Student " <> name <> " returned book number #{book_id}")
	
        @impl Classroom
        def teacher(subject, name), do: IO.puts(name <> " is teaching " <> subject)
	
        @impl Classroom
        def textbook(subject, book), do: IO.puts("The textbook for " <> subject <> " is " <> book)
end

Student.book_issue("Surya", 4569) #Student Surya issued book number 4569
Student.book_return("Kausam", 5700) #Student Kausam returned book number 5700
Student.teacher("English", "Ms. Pant") #Ms. Pant is teaching English
Student.textbook("French", "Intro to French") #The textbook for French is Intro to French
```
Please note that if a module adopting a given behaviour doesn’t implement one of the callbacks required by that behaviour, a compile-time warning will be generated.

Use of `@impl` is highly recommended as it provides the following advantages-
* Code readability is increased, as it is now clear which functions are part of our API and which ones are callback implementations.
* If we define `@impl` before a function that is not a callback, Elixir will generate a warning. This is helpful in case of typos or in case the behaviour definition changes.
* If we use `@impl` in one implementation, we have to declare `@impl` for all the other implementations in the same module (else a warning is generated), hence keeping our modules consistent.