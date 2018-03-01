
* GenServer
* Agent
* Task

UNDER MODIFICATION DO NOT REFER

### PROCESS

* A process is created when we "spawn" a certain function-returns us the PID of that process.
PID is the unique identifier for the given process.

```elixir
defmodule Spawn1 do
  def greet do
    receive do
      {sender, msg} ->
        send (sender, { :ok, "Hello, #{msg}" })
    end
  end
end

# here's a client
pid = spawn(Spawn1, :greet, [])
send (pid, {self(), "World!"})
```
* pid now is binded to the PID of the process spawned,namely greet.

* The output expected here will be "Hello World!"

* Various functionalities of the Process module.-  [Processes](https://hexdocs.pm/elixir/Process.html)

* The general form of a receive construct-

```elixir
receive
  Pattern1 when Guard1  -> exp11, .., exp1n;
  Pattern2 when Guard2  -> exp21, .., exp2n;
  ...
  Other                 -> expn1, .., expnn
end
```
* A receive statement will return the last evaluated expression in the body of the matched clause. 

* Although rarely done, it is possible to write expressions such as Result = receive Msg -> handle(Msg) end, in which a variable (here, Result) is bound to the return value of the receive clause(In this case,the value returned by the handle function). 

* It is considered a better practice to make the receive clause the body of a separate function, and to bind the return value of the function to a variable.(For example,calling greet and assigning to another variable somewhere else.)

### GENSERVER

* An OTP behaviour where we implement certain callbacks.

* [Typical illustration](https://github.com/prasadtalasila/TransportScheduler/wiki/Programming-Elixir#otp-open-telecom-platform-servers)

* While implementing the GenServer behaviour, it always gets messy for the client to keep calling the GenServer functions with this name. Hence, it is always better to have a wrapper API which gives the users a cleaner interface,abstracting out the implementation details.

For example,we have a wrapper function next_number which calls the call() function.

```elixir
def next_number do
    GenServer.call __MODULE__, :next_number
  end

def handle_call(:next_number, _from, current_number) do
    { :reply, current_number, current_number+1 }
end
```
### TASKS

* [Typical illustration](https://github.com/prasadtalasila/TransportScheduler/wiki/Programming-Elixir#tasks-and-agents)

```elixir
worker = Task.async(fn x -> IO.puts("HI") end) 
result = Task.await(worker)
```

### AGENTS

* [Sample Illustration](https://github.com/prasadtalasila/TransportScheduler/wiki/Programming-Elixir#tasks-and-agents)

* Given below is a typical example.The Frequency module here maintains a list of word-frequency pairs in a map.The dictionary is stored in an agent,which is named after the module.

```elixir
#---
# Excerpted from "Programming Elixir ≥ 1.6",
# published by The Pragmatic Bookshelf.
# Copyrights apply to this code. It may not be used to create training material,
# courses, books, articles, and the like. Contact us if you are in doubt.
# We make no guarantees that this code is fit for any purpose.
# Visit http://www.pragmaticprogrammer.com/titles/elixir16 for more book information.
#---
defmodule Frequency do
  
  def start_link do  #Initialise agent with empty map
    Agent.start_link(fn -> %{} end, name: __MODULE__)
  end

  def add_word(word) do #Add 1 to the frequency of word
    Agent.update(__MODULE__, 
                 fn map ->
                      Map.update(map, word, 1, &(&1+1))
                 end)
  end

  def count_for(word) do #Get frequency of word
    Agent.get(__MODULE__, fn map -> map[word] end)
  end

  def words do #Return words in map
    Agent.get(__MODULE__, fn map -> Map.keys(map) end)
  end
  
end
```
---------------------------------------------------------------------------
**NOTE:DEPENDING ON OUR REQUIREMENTS WE CAN USE EITHER TASKS AND AGENTS OR GENSERVER. HENCE, WE SHOULD ALWAYS WRAP OUR IMPLEMENTATION IN MODULES SO THAT WE CAN SWITCH BETWEEN EITHER WAYS WITHOUT AFFECTING THE REST OF THE CODE.**

------------------------------------------------------------------------------
References-

https://www.safaribooksonline.com/library/view/erlang-programming/9780596803940/ch04s03.html


