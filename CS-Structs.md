Structs are extensions built on top of maps that provide compile-time checks and default values. The keyword ```defstruct``` is used to define a struct.
```elixir
defmodule User do
   defstruct name: "John", age: 27
end
```
Structs take the name of the module they are defined in. Also, it is important to note that there can be only one struct inside one module. Now here, we can create ```User``` structs as follows-
```elixir
%User{} # %User{age: 27, name: "John"} defined with default values.
%User{name: "Meg"} # %User{age: 27, name: "Meg"} 
```
Structs provide compile-time guarantees that only the fields (and all of them) defined through defstruct will be allowed to exist in a struct:
```elixir
%User{oops: :field}
** (KeyError) key :oops not found in: %User{age: 27, name: "John"}
```
If we don't specify a default key value when defining a struct, ```nil``` value is assumed. Also we can enforce that certain keys be specified when creating a struct using ```@enforce_keys```.
```elixir
defmodule Product do
   defstruct [:name]
end
%Product{} # %Product{name: nil}

defmodule Car do
   @enforce_keys [:make]
   defstruct [:model, :make]
end
%Car{}
** (ArgumentError) the following keys must also be given when building struct Car: [:make]
    expanding struct: Car.__struct__/1

%Car{make: "Tata"}  # %Car{make: "Tata", model: nil}
%Car{model: "Z45"}  
** (ArgumentError) the following keys must also be given when building struct Car: [:make]
    expanding struct: Car.__struct__/1
```
Accessing and updating the values of fields in a struct can be done as follows-
```elixir
john = %User{} # %User{age: 27, name: "John"}
john.name # "John"
meg = %{john | name: "Meg"} # %User{age: 27, name: "Meg"}
%{meg | oops: :field}
** (KeyError) key :oops not found in: %User{age: 27, name: "Meg"}
```
Note that structs are defined with a fixed set of fields, therefore, after declaration we cannot add more fields to an existing struct.

**Note**: The struct cannot be used in the same context in which it was defined.

## Regarding the dependency struct in the application

1. If we want to use a new implementation of station FSM/ Itinerary, we can just change the dependency struct. With `require`, there would have to be a change in code.

2. We will have trouble with inserting mocks for tests, without the structs.

3. If we have say a new implementation of itinerary which we want to test, we will have to edit all the modules that use the previous itinerary implementation, while with the struct it can happen in one place.

4. Config issues-  Say in test , we are using station and station FSM but mocking itinerary, then the config for the test environment will be to use the actual modules for Station, StationFSM and the mock module for itinerary. But say, in test2 integration test, we want only real modules, no mocks, but the config for the test environment will say that we have to mock module for itinerary.

### Questions:
1.  Coding idiom for nested structures.