This application, being heavily based on concurrency, can experience a performance bottleneck due to large message sizes or excessive amount of messages. 

Elixir processes run on top of the Erlang VM, which is generally very efficient in processing messages of smaller sizes. However, letting the message queue of the process queue-up can decrease the performance of the process by 2-5 times. Erlang provides some functionality through ```process_info``` to analyze the message queue of independent processes, which can be adopted in Elixir:

- Getting the message queue length
```elixir
{:message_queue_len, queue_len} = :erlang.process_info(pid, :message_queue_len)
```
- Getting a general idea of the memory usage
```elixir
:erlang.process_info(pid)
```
This returns the current memory usage as:
```elixir
...
total_heap_size: 1363, 
garbage_collection: [
  max_heap_size: %{error_logger: true, kill: true, size: 0} 
]
...
```
A more detailed analysis of the performance of an Elixir application with respect to message queue sizes is given at:
[Messages Overwhelming](https://medium.com/learn-elixir/messages-overwhelming-b004fbdcaa2a)

#### Faster Processing of Message Queue

Following libraries in Elixir provide support for consuming the message queue faster:

### Workex

Workex is a library that provides better control of the message queue by breaking up the consumer process into two separate processes - one that accepts messages (Workex process) and another that handles the messages (worker process). When the worker process is done processing the current messages, it signals the Workex process to send more messages. Unlike the usual one-by-one approach of consuming messages, the Workex process accepts a block of messages at once. This means all accumulated messages are send to the worker process. This generally leads to faster consuming of the message queue. An analysed example for the same is available here at [sasa1977/Workex](https://github.com/sasa1977/workex).

```elixir
# Start the Workex process
# Aggregate can be Workex.Dict or Workex.Stack
Workex.start_link(__MODULE__, args, aggregate: %Workex.Dict{})
```
Workex also provides a maximum queue limit for limiting the size of the buffer.

```elixir
Workex.start_link(__MODULE__, args, max_size: 100)
```
```max_size``` doesn't work with ```Workex.Dict```.
Documentation for Workex is available at [Workex Docs](https://hexdocs.pm/workex/Workex.html)


