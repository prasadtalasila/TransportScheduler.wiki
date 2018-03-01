* [A must read](https://livebook.manning.com/#!/book/the-little-elixir-and-otp-guidebook/chapter-9/92)

The basic setup involves-
* Implementing the server
* Implementing the [Application](https://hexdocs.pm/elixir/Application.html) behaviour
* Creating config files for each node with appropriate priority orders
* Compiling and running


Once we are thorough with the above,we would like to let our application to run in daemon mode, which 

     1. Compiles 
     2. Sets up the cluster
     3. In fail safe mode

with the help of a single command.

This can be done with-

`elixir --detached --sname foo@localhost -S mix run --no-halt`

* the `--detached` flag helps us get rid of any outputs ,i.e. runs it in _detached mode_.
The output is redirected to /dev/null

* We can check if this BEAM instance is running by-

`epmd -names`

which returns -

```
epmd: up and running on port 4369 with data:
name foo at port 5102
```

### References
1. Chapter 9: Distribution and Fault Tolearance, The Little Elixir and OTP Guidebook, Benjamin Tan Wei Hao. (contains Elixir documentation for distributing the application)
[Online Version](https://livebook.manning.com/#!/book/the-little-elixir-and-otp-guidebook/chapter-9/92)
2. Chapter 9: Applications, Designing for Scalability with Erlang/OTP, Francesco Cesarini and Stephen Vinoski. (contains Erlang equivalent documentation for distributing the application)
3. Chapter 13: Elixir in Action,Saša Jurić 
4. [Elixir Node module](https://hexdocs.pm/elixir/Node.html)
5. [Elixir Application module](https://hexdocs.pm/elixir/Application.html)
6. [Erlang documentation on distributed applications](http://erlang.org/doc/design_principles/distributed_applications.html), [a review article](http://learnyousomeerlang.com/distributed-otp-applications)    
