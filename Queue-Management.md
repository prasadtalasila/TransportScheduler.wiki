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


