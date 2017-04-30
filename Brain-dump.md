List of obstacles and revelations, in reverse chronological order:

# Maru eaddrinuse
Problem sometimes encountered when running application on localhost. Means port 8880 assigned is busy.   
To check process listening on port:
```
sudo lsof -i :8880
```
# Enum String.break error
Pops up whenever input data files are not found by the application release. To rectify, copy data directory into relevant path of executable.

# Message queue
Reasons for process message queue to fill up: [discussion](http://stackoverflow.com/questions/34787776/how-to-deal-with-a-process-message-queue-overflow)   
How to inspect message queue: [example](https://til.hashrocket.com/posts/286ecd4b2c-inspecting-the-process-message-queue)   
```
> send self(), {:error, "this is bad"}
{:error, "this is bad"}
> Process.info(self(), :message_queue_len)
{:message_queue_len, 1}
> send self(), {:hello, "world"}
{:hello, "world"}
> Process.info(self(), :message_queue_len)
{:message_queue_len, 2}
```
Message queues building up in multiple processes eat up memory when application runs for large search space.   
Within callback, information is already propagated to neighbours. There is no need to preserve contents of message queue.

Testing message queue based on code from: [example](http://eddwardo.github.io/elixir/2015/10/22/elixir-pingpong-table/)
```
defmodule Table do
  def ping do
    receive do
      {from, :ping} ->
        IO.puts 'ping process reached, going to respond with :pong'
        :timer.sleep(1000)
        send from, {self(), :pong}
    end
    ping
  end

  def pong do #1
    receive do
      {from, :pong} -> #2
        IO.puts 'pong process reached, going to respond with :ping'
        :timer.sleep(1000) #4
        send from, {self(), :ping} #3
    end
    pong
  end

  def start do
    ping_pid = spawn __MODULE__, :ping, []
    pong_pid = spawn __MODULE__, :pong, [] #5
    {ping_pid, pong_pid}
  end
end
``` 

# Protocols
Understanding protocol usage: [explained](http://culttt.com/2016/06/27/what-are-elixir-protocols/)   
An example given for structures and protocols is:
```
# Define the Struct
defmodule Cart do
  defstruct id: nil, items: []
end

defprotocol Empty do
  def empty?(data)
end

defimpl Empty, for: Map do
  def empty?(map), do: map_size(map) == 0
end

defimpl Empty, for: Cart do
  def empty?(%{items: []}), do: true
  def empty?(_),            do: false
end

# Create a new Struct
cart = %Cart{id: 123}
 
# Check if the Struct is empty
Empty.empty?(cart) #returns true
```
Here this protocol has been implemented for Map type as well as for user defined structure Cart.   

Protocols with pid: [stackoverflow](http://stackoverflow.com/questions/40034052/implementing-a-protocol-with-an-agent-in-elixir)   
Protocols for any standard datatypes or user defined structures may be implemented. Hence if a pid must be passed, it needs to first be stored as an element in a defined struct.   
   
Protocols with multiple arguments: [stackoverflow](http://stackoverflow.com/questions/27678420/what-does-for-in-defimpl-in-elixir-actually-checks-for)   
Only first argument type is checked against the function implementation types.   

# Enum and List
Struggle to flatten a list: [solution](http://variousandsundry.com/cs/blog/2015/07/30/core-elixir-collection-to-list/)   
The solution involved ensuring that list appending operation did not introduce pipes, but commas.   
This is the before and after example shown. When using [ acc | [entry] ] to append list, it can be flattened.
```
iex> list = Augie.reverse(%{a: 1, b: 2, c: 3, d: 4, e: 5, f: 6}) # [ acc | entry ]
[[[[[[[] | {:a, 1}] | {:b, 2}] | {:c, 3}] | {:d, 4}] | {:e, 5}] | {:f, 6}]
iex> List.flatten(list)
** (FunctionClauseError) no function clause matching in :lists.do_flatten/2

iex> list = Augie.reverse(%{a: 1, b: 2, c: 3, d: 4, e: 5, f: 6})  # [ acc | [entry] ]
[[[[[[[], {:a, 1}], {:b, 2}], {:c, 3}], {:d, 4}], {:e, 5}], {:f, 6}]
iex> List.flatten(list)
[a: 1, b: 2, c: 3, d: 4, e: 5, f: 6]
```

# Edeliver
Uses Distillery: [docs](https://github.com/boldpoker/edeliver)   
Use for building releases and deployment.   

# Escript vs Exrm or Distillery
Struggle to keep process running similar to elixir command with --no-halt option: [discussion](https://groups.google.com/forum/#!topic/elixir-lang-talk/XcvgiVJ03EU)   
Not possible to keep a daemon process running so as to communicate with it from some other threads.   

Use Exrm to build a release. Deprecated in favour of Distillery.