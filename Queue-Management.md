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

## Faster Processing of Message Queue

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

## Rate Limiters

Rate limiters provide a limit on the maximum number of actions that can be performed in a specific time period. These actions can be per-user or per-process. Ulf Wiger, CTO of Erlang Solutions suggest rate limiting approach for limiting the maximum memory consumed by an Erlang application.

Following libraries provide this functionality in Elixir:

### ExRated

As mentioned by the creators, "ExRated is an OTP GenServer process that allows you to rate limit calls to something like an external API". This is managed through the ```ExRated.check_rate/3``` function, which takes 3 arguments, the ```bucket_name```(String), ```scale```(Integer) and ```limit```(Integer), which specify the name of the bucket, the time in milliseconds the bucket is valid for and the number of actions that you want to limit to in the specified time limit.

```elixir
ExRated.check_rate("uqc_bucket", 10_000, 5)
# Call inspect_bucket/3 to check on the current status of actions
ExRated.inspect_bucket("uqc_bucket", 10_000, 5) # Takes the same parameters
# Finally, delete the bucket
ExRated.delete_bucket("uqc_bucket")
```

Refer to [ExRated GitHub](https://github.com/grempe/ex_rated) for more.

### Hammer

Hammer also uses the concept of buckets as in ExRated. The Hammer rate-limiter employs the following functions to do its job:
- ```check_rate(id::string, scale_ms::integer, limit::integer)```
- ```inspect_bucket(id::string, scale_ms::integer, limit::integer)```
- ```delete_buckets(id::string)```
- ```make_rate_checker(id_prefix, scale_ms, limit)```

It is used in roughly the same way:
```elixir
# The userid is preferably a unique combination which will limit
# the number of actions which the user can perform to
# 10 in a period of 60,000 milliseconds
Hammer.check_rate("userid", 60_000, 10)
```

Tutorial on Hammer: [Hammer tutorial](https://hexdocs.pm/hammer/tutorial.html)


### References
1. http://erlang.2086793.n4.nabble.com/monitor-message-queue-of-a-process-td2095937.html
1. http://erlang.org/doc/man/erlang.html#process_flag_max_heap_size
1. Indirect specification of application resource limits using system calls in Erlang - prx module ([code](https://github.com/msantos/prx), [wiki](https://github.com/msantos/prx/wiki))
