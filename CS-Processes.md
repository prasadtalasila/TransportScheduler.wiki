UNDER MODIFICATION DO NOT REFER

A processes is said to be created when we "spawn" a certain function which returns us the PID of that process,which is a unique identifier for the given process.

```elixir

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

```
pid now is binded to the PID of the process spawned,namely greet.

The output expected here will be "Hello World!"

Checkout the following link for various kinds of functions associated-  [Processes](https://hexdocs.pm/elixir/Process.html)

The general form of a receive statement-

```elixir


receive
  Pattern1 when Guard1  -> exp11, .., exp1n;
  Pattern2 when Guard2  -> exp21, .., exp2n;
  ...
  Other                 -> expn1, .., expnn
end

```

A receive statement will return the last evaluated expression in the body of the matched clause. 

Although rarely done, it is possible to write expressions such as Result = receive Msg -> handle(Msg) end, in which a variable (here, Result) is bound to the return value of the receive clause(In this case,the value returned by the handle function). 

It is considered a better practice to make the receive clause the body of a separate function, and to bind the return value of the function to the variable.



----------
references-

https://www.safaribooksonline.com/library/view/erlang-programming/9780596803940/ch04s03.html



