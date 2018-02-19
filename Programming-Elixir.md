## MORE ON PATTERN MATCHING

Approaching Elixir requires one to "reprogram" their mind regarding the traditional programming notions.
One of them is the "cornerstone of all programming languages" -assignments.

CRUX- x=a+1 does **NOT mean that we are assigning a+1** to x. We are **_asserting_** that x and a+1 are equal.

Usually,when we say that `x=3`, we say 3 is being assigned to x variable.
```
iex(3)> x=3
3
iex(4)> x+1
4
```

However,in elixir,the '=' sign is NOT an assignment operator. Rather, it is known as the 'match' operator. It is like an assertion,and is successful if there exists some way of making the LHS=RHS.

Here,LHS is a variable while RHS is an integer literal, and a match was made successful by binding x to 1.

To make things more clear,
```
iex(8)> y=1
1
iex(9)> 1=y
1
iex(10)> 2=y
** (MatchError) no match of right hand side value: 1
```
We see that in lines 8 and 9, the match is made successful by binding the variable y to the integer literal 1. However,one could argue that this match could also be made successful in line 10 by matching 2 to y. Elixir doesn't let that happen and only changes the value of the variable on the LHS. In the RHS, if there is a variable,it is replaced with its matched value.

10 can be seen as an assertion saying "2=1" which is obviously false. Note the error,and extract the semantics out of it.

Similarly, if we just reverse the lines, i.e. put `1=a` first, we still get an error because the variable a hasnt yet been defined any value.

Now, let us look at another example

```

iex(19)> list=[1,2,3]
[1, 2, 3]
iex(20)> [a,b,c]=list
[1, 2, 3]
iex(21)> a
1
iex(22)> b
2
iex(23)> c
3
```
All elixir is doing here is looking for 'ways' to make the value on the left side the same as that on the right.This is what is known as "pattern matching".

"A pattern,the LHS is matching if the values(RHS) have the same structure and if each term in the pattern can be matched to the corresponding term in the values."

If we dont care about certain values in the match, we could simply use '_' to ignore,which is like saying "any value is accepted".

Things to note-

1. In a given match, once a variable is bound to a particular value, it retains that value for the rest of the match.
```
iex(24)> [b,b]=[1,2]
** (MatchError) no match of right hand side value: [1, 2]

```
2.However,it may take a new value in a subsequent different match provided its existing value isnt used in the new match.
```
iex(31)> a=1                  
1
iex(32)> [1,a,3]=[1,2,3]
[1, 2, 3]
iex(33)> a
2
iex(34)> [1,a,3]=[a,2,3]
** (MatchError) no match of right hand side value: [2, 2, 3]
```
We can force elixir to use an existing pattern value rather than rebinding the variable.This is done using ^(the pin operator).
```
iex(40)> a=1             
1
iex(41)> [^a,2,3]=[1,2,3]
[1, 2, 3]
iex(42)> a=2             
2
iex(43)> [^a,2]=[1,2]    
** (MatchError) no match of right hand side value: [1, 2]
```


















## WORKING WITH MULTIPLE PROCESSES

```elixir
#---
# Excerpted from "Programming Elixir ≥ 1.6",
# published by The Pragmatic Bookshelf.
# Copyrights apply to this code. It may not be used to create training material,
# courses, books, articles, and the like. Contact us if you are in doubt.
# We make no guarantees that this code is fit for any purpose.
# Visit http://www.pragmaticprogrammer.com/titles/elixir16 for more book information.
#---
defmodule Spawn1 do
  def greet do
    receive do
      {sender, msg} ->
        send sender, { :ok, "Hello, #{msg}" }
    end
  end
end

# here's a client
pid = spawn(Spawn1, :greet, [])
send pid, {self(), "World!"}

receive do
  {:ok, message} ->
    IO.puts message
end

send pid, {self(), "Kermit!"}
receive do
  {:ok, message} ->
    IO.puts message
end
  
```
The above is a very simple example of a sample function which is spawned into a process.On running it,we obtain-

``` 
iex> c("spawn2.exs")
Hello World!
.... just sits there ....
```
The first message is sent back and is printed as "Hello World" but the second one is nowhere to be seen. The second receive do construct just waits for the message but the message is never received , because the it is written to only handle a single message, after which it exits.

One way to deal with it would be to exit after a certain "time limit" with the help of an after statement as shown-

```elixir

#---
# Excerpted from "Programming Elixir ≥ 1.6",
# published by The Pragmatic Bookshelf.
# Copyrights apply to this code. It may not be used to create training material,
# courses, books, articles, and the like. Contact us if you are in doubt.
# We make no guarantees that this code is fit for any purpose.
# Visit http://www.pragmaticprogrammer.com/titles/elixir16 for more book information.
#---
defmodule Spawn3 do
  def greet do
    receive do
      {sender, msg} ->
        send sender, { :ok, "Hello, #{msg}" }
    end
  end
end

# here's a client
pid = spawn(Spawn3, :greet, [])

send pid, {self(), "World!"}
receive do
  {:ok, message} ->
    IO.puts message
end

send pid, {self(), "Kermit!"}
receive do
  {:ok, message} ->
    IO.puts message
  after 500 ->
    IO.puts "The greeter has gone away"
end
  
```
This will make the process exit after 500 milliseconds.
However, we may want to handle multiple instructions.An intuition will be repition,using loops or recursion. Since there is no such concept of a loop in elixir, we make use of recursion by adding a function call to self in the definiton only, as shown-

```elixir
defmodule Spawn4 do
  def greet do
    receive do
      {sender, msg} ->
        send sender, { :ok, "Hello, #{msg}" }
        greet()
    end
  end
end
```
Now,after handling a single message, there is another callback to greet itself which will make it wait for another message.
One concern could be the amount of memory used while the recursive call, which could potentially lead to running out of memory in case of multiple messages.However, Elixir implements "tail call implementation". 
This means that if the last statement to be executed in the function is ONLY THE FUNCTION CALL ITSELF,then the runtime "simply jumps back to the start of the function" rather than creating a new stack.
Note that the last statement must be the function call only, nothing else.(Not even an operation,say multiplication,with the function call).

Now,let us understand the concept of process overhead, and what we mean by "low overhead".
The follow code creates n processes,and each proccess receives a number,increments it,and sends it.

```elixir
#---
# Excerpted from "Programming Elixir ≥ 1.6",
# published by The Pragmatic Bookshelf.
# Copyrights apply to this code. It may not be used to create training material,
# courses, books, articles, and the like. Contact us if you are in doubt.
# We make no guarantees that this code is fit for any purpose.
# Visit http://www.pragmaticprogrammer.com/titles/elixir16 for more book information.
#---
defmodule Chain do
  def counter(next_pid) do    
    receive do
      n -> 
        IO.puts("#{inspect self()} sending #{n+1} to #{inspect next_pid}")
        send next_pid, n + 1
    end
  end

  def create_processes(n) do
    last = Enum.reduce 1..n, self(), 
             fn (_,send_to) -> 
               spawn(Chain, :counter, [send_to]) 
             end 

    send last, 0     # start the count by sending a zero to the last process

    receive do       # and wait for the result to come back to us
      final_answer when is_integer(final_answer) -> 
        "Result is #{inspect(final_answer)}"
    end
  end

  def run(n) do
    IO.puts inspect :timer.tc(Chain, :create_processes, [n])
  end
end
```
Let us go through the code piece by piece.
The counter function received the PID of the next process,and on receiving an integer n,it sends the next pid a message containing n+1, which complies with what we want -a number being received by a process and being sent to the next after being incremented.
The major function we see here is the create_processes function.
 
It is passed n,which is the number of processes which we intend to create. While creation, each process created should know about the process created before it to which it can send the updated number to.
That is being done in `last = .... `.
Before we can understand the 'last' variable assignment, lets look into the Enum.reduce function call.

Quoting directly from Elixir Hexdocs-
https://hexdocs.pm/elixir/master/Enum.html#reduce/2
"
`reduce(enumerable, acc, fun)`


The initial value of the accumulator is acc. The function is invoked for each element in the enumerable with the accumulator. The result returned by the function is used as the accumulator for the next iteration. The function returns the last accumulator.

"
Mapping this definition to the code here, we observe the following-

1.The enumerable here is the the range 1...n ,which is basically 1,2,3...n.

2.In each iteration,the accumulator ( with the initial value here i.e. self()) is passed to the function defined next ,which is 

```elixir

fn (_,send_to) -> 
               spawn(Chain, :counter, [send_to]) 
end

``` 


3.In the above function,a new process is spawned each time in which the counter function runs. Note that the third parameter to spawn is the parameter for counter function,which is the next PID.

This function returns the PID for the newly spawned process ,which becomes the accumulators value for the next iteration.
Hence, everytime we spawn the process,we are letting it know of its previous processes PID in the send_to parameter.

4.The reduce function returns the accumulators final value which is the PID of the very last process spawned,and hence is stored in the variable last.

**Let us summarize it briefly.In the first iteration, the function spawns counter with send_to=self ie. the new process created knows that it will send self() the new message it creates.**
**This process PID is returned to reduce as the next accumulator, say s1. s1 is passed to the new process created in the next iteration and hence it will be the destination for the incoming message sent by the process created next.**
**In this manner,each process created knows about its previous process and hence knows whom the send the message. When the chain starts, the last process starts,keeps sending messages untill it is received by self(). This has been illustrated.**

```
iex(5)> self()
#PID<0.85.0>
iex(6)> Chain.create_processes(5) 
#PID<0.108.0> sending 1 to #PID<0.107.0>
#PID<0.107.0> sending 2 to #PID<0.106.0>
#PID<0.106.0> sending 3 to #PID<0.105.0>
#PID<0.105.0> sending 4 to #PID<0.104.0>
#PID<0.104.0> sending 5 to #PID<0.85.0>
"Result is 5"
```
The following diagram will make things more clear-

[[/images/process1.PNG]]
[[/images/process2.PNG]]

Note that the self() is the last one to receive the message in accordance with the initial value of the accumulator which is self().

Note that guard clauses can be used inside receive do constructs as well.

Coming back to analysing the process overhead,lets look at the run function.It uses a built in Erlang library i.e. tc, which times a functions execution.On passing it the module,function name and arguments, it returns a tuple containing the execution time in microseconds and the function result.

On running it from the command line we get the following results(have removed the IO.puts statement in counter for more clarity)-
```
bgargi@bgargi-Inspiron-7570:~/Desktop$ elixir -r chain.exs -e "Chain.run(10)"
{2111, "Result is 10"}
bgargi@bgargi-Inspiron-7570:~/Desktop$ elixir -r chain.exs -e "Chain.run(100)"
{2334, "Result is 100"}
bgargi@bgargi-Inspiron-7570:~/Desktop$ elixir -r chain.exs -e "Chain.run(1000)"
{4887, "Result is 1000"}
bgargi@bgargi-Inspiron-7570:~/Desktop$ elixir -r chain.exs -e "Chain.run(10000)" 
{29116, "Result is 10000"}
bgargi@bgargi-Inspiron-7570:~/Desktop$ elixir -r chain.exs -e "Chain.run(400000)"

11:36:55.497 [error] Too many processes


** (SystemLimitError) a system limit has been reached
    :erlang.spawn(Chain, :counter, [#PID<0.75.8>])
    chain.exs:21: anonymous fn/2 in Chain.create_processes/1
    (elixir) lib/enum.ex:1856: Enum.reduce_range_inc/4
    chain.exs:19: Chain.create_processes/1
    (stdlib) timer.erl:197: :timer.tc/3
    chain.exs:33: Chain.run/1
    (stdlib) erl_eval.erl:670: :erl_eval.do_apply/6
bgargi@bgargi-Inspiron-7570:~/Desktop$ elixir --erl "+P 1000000" -r chain.exs -e "Chain.run(400000)
> "
{953754, "Result is 400000"}
bgargi@bgargi-Inspiron-7570:~/Desktop$ elixir --erl "+P 1000000" -r chain.exs -e "Chain.run(1000000)
"
{2370193, "Result is 1000000"}
```

Note that we can change the default value of the maximum number of processes(after the error was encountered).
We note that we ran about a million processes **SEQUENTIALLY** in about 2370.193 ms which is about 3 seconds!

This can help illustrate how lightweight elixir processes are.
It is suggested that the reader should execute the same code on their machines and checkout the time.These results were obtained on a machine with 8GB ram and an Intel i5 quad core processer.




LINKING PROCESSES-

```elixir
#---
# Excerpted from "Programming Elixir ≥ 1.6",
# published by The Pragmatic Bookshelf.
# Copyrights apply to this code. It may not be used to create training material,
# courses, books, articles, and the like. Contact us if you are in doubt.
# We make no guarantees that this code is fit for any purpose.
# Visit http://www.pragmaticprogrammer.com/titles/elixir16 for more book information.
#---
defmodule Link2 do
  import :timer, only: [ sleep: 1 ]

  def sad_function do
    sleep 500
    exit(:boom)
  end
  def run do
    spawn_link(Link2, :sad_function, [])
    receive do
      msg -> 
        IO.puts "MESSAGE RECEIVED: #{inspect msg}"
    after 1000 ->
        IO.puts "Nothing happened as far as I am concerned"
    end
  end
end

Link2.run
```
we will see-
```
$ elixir -r link2.exs
** (EXIT from #PID<0.35.0>) :boom

```
On linking 2 processes,each has information about when the other exits and if the child process dies i.e. exits,it kills the other.
-Trapping
Handling exit signals from a linked process gracefully in the form of a sophisticated message
-Monitoring
Similar to linking, but only one way.
 
When to link and when to monitor?
-If two processes should be working together and the termination of one should lead to that of the other,link.
-If we simply want to keep track of the process and know when and why it terminates ,monitor.


### PARALLEL MAPPING

A regular map function returns a list after applying a certain function to each of the elements of the enumerable passed onto it. A parallel map function does the exact same thing,but creates separate processes for separate elements in the collection.

```elixir

#---
# Excerpted from "Programming Elixir ≥ 1.6",
# published by The Pragmatic Bookshelf.
# Copyrights apply to this code. It may not be used to create training material,
# courses, books, articles, and the like. Contact us if you are in doubt.
# We make no guarantees that this code is fit for any purpose.
# Visit http://www.pragmaticprogrammer.com/titles/elixir16 for more book information.
#---
defmodule Parallel do
  def pmap(collection, fun) do
    me = self()
    collection
    |> Enum.map(fn (elem) ->
         spawn_link fn -> (send me, { self(), fun.(elem) }) end
       end)
    |> Enum.map(fn (pid) ->
         receive do { ^pid, result } -> result end
       end)
  end
end

```
Here,note the use of the "pipe operator"- |> which passes the output from one side as an input to the other.
Note the sequential order. First, the transformation maps the collection into a list of PIDs.(spawn_link here creates the process AND links it to the current calling process).

Now,this collection goes as an input to the next transformation which converts reach PID to the result obtained from that process.Note how we prevented ourselves from getting into a messy nesting of function calls, with the help of |>. In "Introducing Elixir" by Laurent and Eisenberg, it has been suggested that this should be read out as "goes into".

We notice that ^pid is used. If we dont use it, we get results in a random order.

USING ^PID
```
iex(1)> c("pmap.exs")
[Parallel]
iex(2)> Parallel.pmap 1..10, &(&1*&1)
[1, 4, 9, 16, 25, 36, 49, 64, 81, 100]

```
USING _PID(Receive takes responses in the order the processes send them)

```
iex(5)> c("pmap.exs")                
warning: redefining module Parallel (current version defined in memory)
  pmap.exs:9

[Parallel]
iex(6)> Parallel.pmap 1..10, &(&1*&1)
[1, 4, 9, 16, 25, 36, 49, 64, 81, 100]


```
??/? DONT UNDERSTAND USE(PG 199)




## NODES
Node.self gives the current node name. What is a node?A running erlang VM.
We can set name using --s
remote node- PID Format changes
Node.list will give us the list of nodes our node currently knows about
on connecting both of them,we can not only run functions on our node but on the other too.

```
Window #1
$ iex --sname node_one
iex(node_one@light-boy)>
Window #2
$ iex --sname node_two
iex(node_two@light-boy)> Node.list
[]
iex(node_two@light-boy)> Node.connect :"node_one@light-boy"
true
iex(node_two@light-boy)> Node.list
[:"node_one@light-boy"]

iex(node_one@light-boy)> func = fn -> IO.inspect Node.self end
#Function<erl_eval.20.82930912>
We can run this with the spawn function.
iex(node_one@light-boy)> spawn(func)
#PID<0.59.0>

iex(node_one@light-boy)> Node.spawn(:"node_one@light-boy", func)
#PID<0.57.0>
node_one@light-boy
iex(node_one@light-boy)> Node.spawn(:"node_two@light-boy", func)
#PID<7393.48.0>
node_two@light-boy


```

What we see that even if the process was spawned on node2, we would expect to get an output there. However,since it was created on node one,the process also appears back on node one.It leads us to knowing about a "leadership" which among many things also entails the control of input and output on a single node.

Also,2 nodes are allowed to connect only if the node's cookies match.

### PASSING PIDs AND MESSAGES BETWEEN NODES.

A PID consists of three numbers separated by '.' but is essentially made up of 2 components- node id and process id. When we run a process on our node, the node id is always 0. However, when we export this PID to another node, the node id is the node number on which the process lives.


The below example illustrates how we can run client and server on two different nodes. Lets look at the code first.

```elixir

#---
# Excerpted from "Programming Elixir ≥ 1.6",
# published by The Pragmatic Bookshelf.
# Copyrights apply to this code. It may not be used to create training material,
# courses, books, articles, and the like. Contact us if you are in doubt.
# We make no guarantees that this code is fit for any purpose.
# Visit http://www.pragmaticprogrammer.com/titles/elixir16 for more book information.
#---
defmodule Ticker do

  @interval 2000   # 2 seconds
  @name     :ticker

  def start do
    pid = spawn(__MODULE__, :generator, [[]])
    :global.register_name(@name, pid)
  end

  def register(client_pid) do
    send :global.whereis_name(@name), { :register, client_pid }
  end

  def generator(clients) do
    receive do
      { :register, pid } ->
        IO.puts "registering #{inspect pid}"
        generator([pid|clients])
    after
      @interval ->
        IO.puts "tick"
        Enum.each clients, fn client ->
          send client, { :tick }
        end
        generator(clients)
    end
  end
end

defmodule Client do

  def start do
    pid = spawn(__MODULE__, :receiver, [])
    Ticker.register(pid)
  end

  def receiver do
    receive do
      { :tick } ->
        IO.puts "tock in client"
        receiver()
    end
  end
end

```

On the server side, the a function spawns the generator process and registers it with the name ticker.
The key thing here which explicitly tells us about working across nodes is ` global.register_name.....`.
This takes into consideration multiple nodes while naming processes("global scope").

The register function allows the client to be registered in the list of those who want to be ticked. It finds the pid with the name ticker on a global scope,ie across all nodes and passes it on the client pid to be added.

Note that this could have directly been done by sending the `{:register,..` message to the server directly, but the register function provides a neat interface and 'decouples' the client and server working.We get more flexibility to change our working of registration in future,with this sort of a catcher function.

The generator function which is spawned,receives a client list-essentially a list of client PIDs (which is initially empty-see the third parameter of spawn function in start function). It waits for a tuple containing the register message and pid,and again calls itself by adding the pid to the clients list. (Note the use of head and tail matching).

Alternately,it aims to send tick messages to all its clients every 2 seconds, and hence after the interval specified,for each client ,it sends the client a :tick atom,after which it waits.

On the client side,there is simply a startup function which spawns a receiver function,that responds to a given tick received in client as tock.


TO get the main idea of running these on different nodes, we will start server on node one and client on node two.

(the initial ticks are because of the IO.PUTS)
```
iex(node1@bgargi-Inspiron-7570)5> Ticker.start()
:yes
tick                              
tick                              
tick                              
tick                              
tick                              
registering #PID<13402.108.0>     
tick                              
tick                              
tick                              
tick                              
tick     
```

Meanwhile, in node2,

```
iex(node2@bgargi-Inspiron-7570)4> Client.start()
{:register, #PID<0.108.0>}
tock in client                    
tock in client                    
tock in client                    
tock in client                    
tock in client                    
tock in client                    
tock in client                    
tock in client                    
tock in client     

```

This keeps going on and if we open more terminal windows and keep adding clients, we can see it happen in real time. This example does not show any method of handling errors or terminating processes, it simply explains how different nodes can communicate with each other illustrated by the client server model.

-Group leader,we register a given name as the group leader then all the outputs appear on that window.

window2
```
$ iex --sname two
iex(two@light-boy) > Node.connect(:"one@light-boy")
true
iex(two@light-boy) > :global.register_name(:two, :erlang.group_leader)
:yes

```
and then on window 1
```
iex(one@light-boy) > two = :global.whereis_name :two
#PID<7419.30.0>
iex(one@light-boy) > IO.puts(two, "Hello")
:ok
iex(one@light-boy) > IO.puts(two, "World!")
:ok
```
will show(on window 2)

```
Hello
World
iex(two@light-boy) >

```

### A PEEP INTO LINKING MODULES:BEHAVIOURS AND USE

An Elixir behaviour is a list of functions. It is used by a module to declare that the  module is going to implement those functions mentioned the behaviour. Hence, it is like an "interface" in Java.
We will see in the proceeding chapters as to behaviours provide us with a way to "document" as well as "enforce" the public functions that a module should implement.

When we say `use GenServer`, we get 1. a behaviour that specifies the gen_server callbacks and 2.The default implementations for those callbacks.

More on behaviours can be found on [Behaviours](https://github.com/prasadtalasila/TransportScheduler/wiki/Behaviour,-Protocols-and-Polymorphism#behaviour)


### OTP (OPEN TELECOM PLATFORM): SERVERS

To start with, OTP is a "collection" of libraries along with a database(Mnesia) and Erlang,which defines a "structure" for our program.This "structure" is defined in terms of "heirarchies of applications", wherein each application consists of a number of processes.

However,they are not any arbitrary processes. Each follows a certain convention or a "behaviour". Each behaviour when implemented runs in a separate process. 

The behaviour which will be discussed in this chapter is that of the GenServer.The following table clearly lists out the callbacks which can (optionally) be defined in our module , and which calls they are triggered by-

[[/images/tablegenserver]]

(Image taken from Introducing Elixir-By Laurent and Eisenberg)

We will use implement this behaviour in the following example

```elixir


#---
# Excerpted from "Programming Elixir ≥ 1.6",
# published by The Pragmatic Bookshelf.
# Copyrights apply to this code. It may not be used to create training material,
# courses, books, articles, and the like. Contact us if you are in doubt.
# We make no guarantees that this code is fit for any purpose.
# Visit http://www.pragmaticprogrammer.com/titles/elixir16 for more book information.
#---
defmodule Sequence.Server do
  use GenServer                

  def init(initial_number) do   
    { :ok, initial_number }
  end

  def handle_call(:next_number, _from, current_number) do   
    {:reply, current_number, current_number + 1}
  end

  def handle_cast({:increment_number, delta}, current_number) do
    { :noreply, current_number + delta}
  end
  
  def format_status(_reason, [ _pdict, state ]) do #Customize state display of server
    [data: [{'State', "My current state is '#{inspect state}', and I'm happy"}]]                                                                   
  end
  
end
```
The  `use genserver` line here lets us handle the callbacks.Even though there are default implementations for these callback functions,we can override them with our application oriented implementations. A brief description of these-

1. `GenServer.start_link(module_name,initial_value,[list of options])` triggers `init(initial_value)`.

RETURNS- `{:ok,state}` on success and `{:stop,reason}` on failure.


2. `GenServer.call(pid,request)` triggers `handle_call(request,from,state)`.The `from` argument here is a tuple containing the PID of the client with a unique tag.

RETURNS- `{:reply,result,new_state [,:hibernate|timeout]}` or `{:stop,reason,reply,new_state}` signalling after sending the response that the server is going to terminate.

It should be noted that the default implementation always stops the server with a :bad_call error and hence this callback should always be implemented. 


3. `GenServer.cast(pid,request)` triggers `handle_cast(request,state)` which handles asynchronous messages wherein the client doesnt have to wait for a reply.

RETURNS- `{:noreply,new_state}` or `{:stop,reason,new_state}`.

Like the handle_call function,the default inplementation stops the  server with a :bad_cast error.

4. Any random messages like timeout messages are handled by handle_info. Also,messages sent to the PID using send are also sent to this function,bypassing the GenServer.

An implementation-

```
iex> { :ok, pid } = GenServer.start_link(Sequence.Server, 100)
{:ok,#PID<0.60.0>}
iex> GenServer.call(pid, :next_number)
100
iex> GenServer.call(pid, :next_number)
101
iex> GenServer.cast(pid, {:increment_number, 200})
:ok
iex> GenServer.call(pid, :next_number)
302
```

The third parameter of the start_link functions provides us with a variety of options which we can use. One of them is the debug trace,which prints the message activity.

```
iex> {:ok,pid} = GenServer.start_link(Sequence.Server, 100, [debug: [:trace]])
{:ok,#PID<0.68.0>}
iex> GenServer.call(pid, :next_number)
*DBG* <0.68.0> got call next_number from <0.25.0>
*DBG* <0.68.0> sent 100 to <0.25.0>, new state 101
100
iex> GenServer.call(pid, :next_number)
*DBG* <0.68.0> got call next_number from <0.25.0>
*DBG* <0.68.0> sent 101 to <0.25.0>, new state 102
101
```
get_status is another useful sys function:

```
iex> :sys.get_status pid
{:status,#PID<0.57.0>,{:module,:gen_server},[["$ancestors": [#PID<0.25.0>],
"$initial_call":
{Sequence.Server,:init,1}],:running,#PID<0.25.0>,[],
[header: 'Status for generic server <0.57.0>',
data: [{'Status',:running},{'Parent',#PID<0.25.0>},{'Logged events',[]}],
data: [{'State',102}]]]}
```

---------------------------------------------------------------
### OTP:SUPERVISORS

Now that we are comfortable with the basics of implementing the GenServer behaviour, the next step is to handle unexpected messages and errors which force the application to stop,leading to loss of all requests.. Like the GenServer behaviour,we have an OTP _Supervisor_ behaviour which performs the monitoring and restarting of processing in case of failures.

Let us examine the following code-

```elixir
defmodule Sequence do
  use Application

  def start(_type, _args) do
    # List all child processes to be supervised
    children = [
      worker(Sequence.server,[123])
    ]

    opts = [strategy: :one_for_one, name: Sequence.Supervisor]
    {:ok,pid}=Supervisor.start_link(children, opts)
  end
end
```
The start function creates a supervisor. When the application starts, the function start is called. 
It creates a list of child servers,using the `worker` function. `[123]` denotes the initial parameter.Now,on calling `Supervisor.start_link(children,opts)`,we pass the list of child specifications and options,and for **each** of these children the supervisor process will call start_link function.(the same function defined in the previous chapter).

On trying this out,

```
iex> Sequence.Server.increment_number 3
:ok
iex> Sequence.Server.next_number
126
iex(3)> Sequence.Server.increment_number "cat"
:ok
iex(4)> 14:22:06.269 [error] GenServer Sequence.Server terminating
Last message: {:"$gen_cast", {:increment_number, "cat"}}
State: [data: [{'State', "My current state is '127', and I'm happy"}]]
** (exit) an exception was raised:
** (ArithmeticError) bad argument in arithmetic expression
(sequence) lib/sequence/server.ex:27: Sequence.Server.handle_cast/2
(stdlib) gen_server.erl:599: :gen_server.handle_msg/5
(stdlib) proc_lib.erl:239: :proc_lib.init_p_do_apply/3
iex(4)> Sequence.Server.next_number
123
iex(5)> Sequence.Server.next_number
124
```
We notice that on passing a bad argument, we get a detailed error report. Moreover,on again calling the next_number function we see that the server has restarted with the initial parameter that was 123.
However,this process doesnt have any memory of the last previous value.Hence, when our server has a meaning of "state" to it, it is essential that we keep track of the last state before it crashes.

A natural solution that comes up is to make a different worker process which keeps track of the state so that whenever the server crashes, we can recover the number from this process. Lets call it "stash".

Note that, we will also have to monitor and supervise the stash process itself, for which we will create another umbrella supervisor. The structure proposed is as follows-

[[/images/supervisor_tree]]

The main supervisor will keep track of the stash worker and the second supervisor,which further takes care of our sequence server.

In order to access the last value,the sequence server needs to know the PID of the stash.
----------------------------------------
### OTP:APPLICATIONS

> _It might help to see the word application and in your head but pronounce it component or service_

An application can be thought of as a "bunch of code" with a "descriptor".
Let us look into the mix.exs file which is generated.There is a file "name.app" associated with our project which contains the specifications for the runtime environment.Mix creates this file by combining the information from itself and the compilation.

When we create a project using `mix new --sup sequence`,it adds information to the mix.exs file as follows-

```
 def application do
    [
      mod: {
        Sequence,[]}
    ]
  end
```  
This means that the top level module is Sequence.It is assumed that it will have a `start` function.The parameters are passed as an empty list.

Recall that we hardcoded the call to startlink to pass 123 to our application.

```elixir
def start(_type, _args) do
    # List all child processes to be supervised
    children = [
      worker(Sequence.server,[123])
    ]

    opts = [strategy: :one_for_one, name: Sequence.Supervisor]
    {:ok,pid}=Supervisor.start_link(children, opts)
  end
```

We can do the same from the mix.exs file itself, by writing-

```
def application do
    [
        mod: {Sequence,456}
        registered: [Sequence.Server]
    ]
    
end
```


and modify our `start` function as 

```elixir
def start(_type, initial_number) do
   Sequence.Supervisor.start_link(initial_number)
  end
```
Note that the register option lists the name that our application will register.
One should try `mix compile` and see the .app file generated.





-----------------------------------------
### TASKS AND AGENTS
Tasks and agents are simple Elixir abstractions, which -

1. "Let us not be bothered with the low level details of spawn,send and receive".

and at the same time 

2. "Dont give us the extra control that writing our own GenServer gives us."

* ** WHAT IS A TASK?** A function that runs in the background. A simple example-

```elixir
#---
# Excerpted from "Programming Elixir ≥ 1.6",
# published by The Pragmatic Bookshelf.
# Copyrights apply to this code. It may not be used to create training material,
# courses, books, articles, and the like. Contact us if you are in doubt.
# We make no guarantees that this code is fit for any purpose.
# Visit http://www.pragmaticprogrammer.com/titles/elixir16 for more book information.
#---
defmodule Fib do
  def of(0), do: 0
  def of(1), do: 1
  def of(n), do: Fib.of(n-1) + Fib.of(n-2)
end

IO.puts "Start the task"
worker = Task.async(fn -> Fib.of(20) end) 
IO.puts "Do something else"
# ...
IO.puts "Wait for the task"
result = Task.await(worker)

IO.puts "The result is #{result}"
```
The `Task.async....` call "spawns" the given function in another process and returns a "task descriptior" which is essentially a PID and a ref used to identify the task later.

Once this is done,the code keeps running and the `Task.await..` and uses the task descriptor to wait and fetch the return value.

On running,we observe-

```
Start the task
Do something else
Wait for the task
The result is 6765
```

We can also pass the module name,function name and arguments if any by making the following changes-

```elixir
worker = Task.async(Fib, :of, [20])
result = Task.await(worker)
IO.puts "The result is #{result}" 
```

--tasks and supervision 

1. link a task to a currently supervised process by using `start_link` instead of `async`.If the function running in the task crashes, `start_link` usage will make the process end immediately while the usage of `async` will end the process when we call `await` on the crashed task.
2.Can directly supervise tasks by mentioning it as a child.
```elixir
children = [
    worker(Task,[ fn -> do_something_random() end ])
]
```

* **WHAT IS AN AGENT?** A background process that maintains state.

```
iex> { :ok, count } = Agent.start(fn -> 0 end)
{:ok, #PID<0.69.0>}
iex> Agent.get(count, &(&1))
0
iex> Agent.update(count, &(&1+1))
:ok
iex> Agent.update(count, &(&1+1))
:ok
iex> Agent.get(count, &(&1))
2
```

Note that `&(&1)` is same as `fn x-> x end` and hence `&(&1 + 1)` is same as `fn x -> x + 1 end`.
From the above example, it is clear that the get function lets us question the state by applying the function provided in the second argument to the state and replying with a result.The update differs from get only in the aspect that it actually changes the value of its state after applying the function.
Also note that count stores the PID in which this agent is runnning.

Checkout [Agents-Coding Style](https://github.com/prasadtalasila/TransportScheduler/wiki/CS-Processes#agents-typical-use) for an example of usage of agents.

It should be noted that agents and tasks run as OTP servers and thus we can easily distribute them. This can be done  by giving them a global name- `@name {:global,__MODULE__}`
Hence, now when we pass - `Agent.start_link(....,name: @name)` and connect to nodes and start it on only one of the nodes, the other node will still respond to a query.


-----------------------------------------------------------------------
# SOME QUESTIONS -

1. Can we produce a module,or have a pluggable system for Erlang mailbox/message processing?Aiming to let Erlang manage the queue management in the mailbox to save ourselves from the copy overhead.

2. Can we monitor an existing process ? ( and not spawn and monitor,just monitor.)
ANS- YES WE CAN. With the help of monitor function in the process module.

https://hexdocs.pm/elixir/Process.html#monitor/1

3. Can we have a group leader spawning out processes on clusters (distributing them) using an elixir config file? (first try with a hello world)

-----------------------------------------------------------------------
# SOME OTHER POINTS -

1. A PID identifies a process uniquely ONLY within a given NODE. 2 nodes CAN have the same PID.
Or,the scope for PID uniqueness is a NODE.


















 