# Elixir Process
Refer: [Elixir process](http://elixir-lang.org/getting-started/processes.html)

In Elixir, all code runs inside processes. Processes are isolated from each other, run concurrent to one another and communicate via message passing.

We can write processes that loop infinitely, maintain state (say an Elixir Map), and send and receive messages. Any process that knows the PID will be able to send that process messages and manipulate the state.

# GenServer
Refer: [GenServer](http://elixir-lang.org/getting-started/mix-otp/genserver.html)

A GenServer is implemented in two parts: the client API and the server callbacks.

We use the Elixir provided API for building generic servers (called GenServer), powered by processes underneath.
+ Function start_link/3 starts a new GenServer and terminate/2 is used for exit and cleanup
+ For call/2 requests, we implement a handle_call/3 callback
+ For cast/2 requests, we implement a handle_cast/2 callback

# GenStateMachine
Refer: [GenStateMachine](https://hexdocs.pm/gen_state_machine/GenStateMachine.html)

The GenStateMachine behaviour abstracts the state machine.
Available functionality is similar to that of GenServer.

# TransportScheduler Process Model
TransportScheduler runs independent processes for each transport station.

(the following is yet to be implemented)

When a query arrives, message passing between these processes will be used to propagate the query and the collect back the final response.