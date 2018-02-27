A small demonstration involving setting up a cluster of nodes and then spawning processes on all of them.

Initially we have a `sys.config` file in the project directory which sets up the cluster which we want to set up. For example,here we are connecting nodes g1,g2,g3.

```
[{kernel,
  [
    {sync_nodes_optional, ['g2@bgargi-Inspiron-7570', 'g1@bgargi-Inspiron-7570','g3@bgargi-Inspiron-7570']},
    {sync_nodes_timeout, 10000}
  ]}
].
```

Refer to [Cluster Setup](https://dockyard.com/blog/2016/01/28/running-elixir-and-phoenix-projects-on-a-cluster-of-nodes) for the format of the file.

NOTE-The mix config file (config.exs) can also be used for the same purpose ,however it is better if we keep the setting up of our nodes separate from the mix config,which is like a "binary" for our application.
 
Now lets take a look at the lib/demo.ex file

```elixir

defmodule Demo do
use Application
  @moduledoc """
  Documentation for Demo.
  """

  @doc """
  Hello world.

  ## Examples

      iex> Demo.hello
      :world

  """
	def greet do
		IO.inspect Node.self
	end

 	def hello do
		Enum.each Node.list, fn node -> 
                        #IO.inspect node
			Node.spawn(node,Demo,:greet,[])
		end
	end

end
```

The function `hello/0` traverses through the list of connected nodes and for reach of them,it spawns a function specified by the `Node.spawn/4` function.Hence,running this from a node "distributes" different _______ on different nodes.We can expand this idea for running separate GenServer workers.



### References
1. Chapter 9: Distribution and Fault Tolearance, The Little Elixir and OTP Guidebook, Benjamin Tan Wei Hao. (contains Elixir documentation for distributing the application)
[Online Version](https://livebook.manning.com/#!/book/the-little-elixir-and-otp-guidebook/chapter-9/92)

1. Chapter 9: Applications, Designing for Scalability with Erlang/OTP, Francesco Cesarini and Stephen Vinoski. (contains Erlang equivalent documentation for distributing the application)

1. [Elixir Node module](https://hexdocs.pm/elixir/Node.html)
1. [Elixir Application module](https://hexdocs.pm/elixir/Application.html)
1. [Erlang documentation on distributed applications](http://erlang.org/doc/design_principles/distributed_applications.html), [a review article](http://learnyousomeerlang.com/distributed-otp-applications)    
