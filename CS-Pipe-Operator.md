Since functional languages deal with many functions, it is common to find a scenario of multiple nested calls. For example, ```a(b(c(d(e(f(x),y),z))))```is hard to read.

We can motivate the problem of readability with another example.
```elixir
defmodule Account do
    def balance(initial, spending) do
	    interest(discount(initial, 10), 0.1
    end

    def discount(total, amount) do
    end

    def interest(total, rate) do
    end
end
```
Temporary variables are not the best solution-
```elixir
defmodule Account do
    def balance(initial, spending) do
        discount_amt = discount(initial, 10)
        interest_amt = interest(discount_amt, 0.1)
        interest_amt
    end
end
```
Instead, we can use the pipe operator. The pipe operator |> takes the output from the expression on the left and passes it as the first argument to the function call on the right.

It also highlights the flow of data being transformed by a series of functions and is much easier to read, as shown below-
```elixir
defmodule Account do
    def balance(initial, spending) do
        discount(initial, 10)
        |> interest(0.1)
        |> format("$")
    end
end
```

Logically, the above code is equivalent to,
```elixir
defmodule Account do
    def balance(initial, spending) do
        a = discount(initial, 10)
        b = interest(a, 0.1)
        format(b, "$")
    end
end
```