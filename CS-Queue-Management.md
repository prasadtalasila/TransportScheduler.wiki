Selective receive is not possible on GenServer. We need a input queue manager which is a plain Elixir process that can perform selective reception and aggregation of queries before the filtered queries are fed to station GenServer process.

The regular Elixir process also needs to implement a min-heap tree so that we get to prioritize the next message to work on. Check out the `gb_trees` module of Elixir / Erlang.

### References
1. http://learnyousomeerlang.com/more-on-multiprocessing#selective-receives
1. https://elixirforum.com/t/otp-genserver-and-selective-receive/3159

