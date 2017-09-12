# Elixir Process
Refer: [Elixir process](http://elixir-lang.org/getting-started/processes.html)

In Elixir, all code runs inside processes. Processes are isolated from each other, run concurrent to one another and communicate via message passing.

We can write processes that loop infinitely, maintain state (say an Elixir Map), and send and receive messages. Any process that knows the PID will be able to send that process messages and manipulate the state.

# Traditional Concurrency Techniques
Refer: [Concurrency](https://rocketeer.be/articles/concurrency-in-erlang-scala/)

The traditional method of implementing concurrency in a programming language is by the use of threads. In this model, the execution of the program is split up into concurrently running tasks. It is as if the program is being executed multiple times, however each copy of the program is operating on shared memory. This can lead to a series of problems, the first of which is the *lost-update problem*. Suppose that two process try to increment the value of a shared object. Both processes retrieve the object's value, increment it and then store it back into the shared object. As these operations are not atomic, it is possible that their execution gets interleaved, leading to an incorrectly updated value of the shared object.

This problem can be solved by the use of locks. Locks provide mutual exclusion, meaning that only one process can acquire the lock at a given time. Lost-update problems are avoided by using a locking protocol and making sure that the right locks are acquired before using an object. However, locks can lead to another problem known as the *deadlock* problem. This happens when two processes try to acquire the same set of locks A and B. When both do so, but in a different order, a deadlock occurs since both processes wait for the other to release the lock, which will never happen.

Elixir takes a different approach to concurrency: the **Actor Model**.

# Elixir Process Model
Refer: [Actor Concurrency Model](https://rocketeer.be/articles/concurrency-in-erlang-scala/), [Seven Concurrency Models in Seven Weeks](http://ontheroad.qiniudn.com/blog/resources/Seven%20Concurrency%20Models%20in%20Seven%20Weeks.pdf_9f63659e283556c488223d044c8c8bd1)

Elixir uses the Actor Concurrency Model for creation and handling of various lightweight processes. In this model, each object is an actor - an entity with a mailbox and a behaviour. Messages that are exchanged between actors will be buffered in the mailbox. On receiving a message, the behaviour of the actor is executed and the actor can then send a number of messages to other actors, create a number of actors and assume new behaviour for the next message to be received.

A very important thing to note, is that all communications are performed asynchronously i.e. the sender doesn't wait for a message to be received upon sending it; instead it immediately continues execution after sending the message. Messages are sent asynchronously to a mailbox instead of directly to the actor. Hence, the actors are *decoupled* - they run at their own speed and don't block when sending messages. The mailbox is a queue, and hence the concurrently running actors handle messages sequentially. These messages shall be delivered to the destination process, though the order, as such, is not guaranteed beforehand.

Also, all communications happen in the form of messages: there is no shared state between the actors. Hence, if one actor wants to obtain the internal state information of another actor, then it must use message passing to request this information. This allows actors to control access, to their state, avoiding problems like the lost-update problem, since actors retain mutable state but don't share it. Manipulation of the internal state of processes takes place through messages. However, if a sent message expects a reply, then the actor model doesn't provide direct support for it.

Each actor runs independently with other actors, hence each actor can be seen as a small independently running process.

Elixir, by virtue of being built on top of Erlang, follows its principles of the Actor Concurrency Model.
Erlang uses a preemptive schedule for the scheduling of processes. When they have to be executed for a very long period of time or when they enter a `receive` statement with no messages available, the process is halted and placed on a scheduling queue. This allows for a large number of processes to run, with a certain amount of fairness. Long computations won't cause other processes to become unresponsive.

Fault detection is done using a supervisor, which is a system process that monitors one or more worker processes and takes appropriate action if they fail. In Elixir, you create a process that marks itself as a system process and then acts as a supervisor.

Actor programs follow a "let it crash" philosophy that allows an actor's supervisor to address the problem instead. Benefits of the same include:
* The code is simpler and easier to understand, with a clear separation between “happy path” and fault-tolerant code.
* Actors are separate from one another and don’t share state, so there’s little danger that a failure in one actor will adversely affect another. In particular, a failed actor’s supervisor cannot crash because the actor it’s supervising crashes.
* As well as fixing the error, a supervisor can log it so that instead of sweeping problems under the carpet, we become aware of them and can take remedial action.

Post May 2006, the Erlang run-time environment has support for symmetric multiprocessing (SMP), which means that it is able to schedule processes in parallel on multiple CPUs, allowing it to take advantage of multi-core processors. An Erlang lightweight process (actor) will never run in parallel on multiple processors, but using a multi-threaded run-time allows multiple processes to run at the same time.

### References ###
[Tutorial on Actor model](http://www.brianstorti.com/the-actor-model/)    
[Detailed overview](http://wiki.c2.com/?ActorsModel)    
[Difference between KPN and Actor Models](http://stackoverflow.com/questions/9683043/difference-between-kahn-process-network-and-actor-model)  Summary: KPN is a special case of Actor model    
[Erlang memory model](https://hamidreza-s.github.io/erlang%20garbage%20collection%20memory%20layout%20soft%20realtime/2015/08/24/erlang-garbage-collection-details-and-why-it-matters.html)    
[Erlang message passing model](http://stackoverflow.com/questions/30710923/erlang-message-passing-architecture?rq=1)    


# GenServer
Refer: [GenServer](http://elixir-lang.org/getting-started/mix-otp/genserver.html)

A GenServer is implemented in two parts: the client API and the server callbacks.

We use the Elixir provided API for building generic servers (called GenServer), powered by processes underneath.
+ Function start_link/3 starts a new GenServer and terminate/2 is used for exit and clean up.
+ For call/2 requests, we implement a handle_call/3 callback
+ For cast/2 requests, we implement a handle_cast/2 callback

Also see a helpful library named [exactor](https://github.com/sasa1977/exactor) for utilizing Genserver functionality. If we want to utilize FSM functionality inside Genserver, use [FSM](https://github.com/sasa1977/fsm) module.

# GenStateMachine
Refer: [GenStateMachine](https://hexdocs.pm/gen_state_machine/GenStateMachine.html)

The GenStateMachine behaviour abstracts the state machine. Available functionality is similar to that of GenServer. The goal of GenStateMachine is to abstract the "receive" loop for developers, automatically handling system messages, support code change, synchronous calls and more. Therefore, one must never call a “receive” block inside the GenStateMachine callbacks as doing so will cause the GenStateMachine to misbehave. IPC (Inter-Process Communication) is achieved by using functions that implement the required callbacks.

# TransportScheduler Process Model
TransportScheduler runs independent processes for each transport station.

(the following is yet to be implemented)

When a query arrives, message passing between these processes will be used to propagate the query and then collect back the final response.