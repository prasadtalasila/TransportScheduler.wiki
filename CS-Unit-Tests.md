Testing is an important part of developing software. Unit testing is a level of software testing where individual units/ components of a software are tested. [ExUnit](https://hexdocs.pm/ex_unit/ExUnit.html) is the unit testing framework for Elixir.

Tests are implemented as Elixir scripts so we use the `.exs` file extension. Before we can run our tests we need to start ExUnit with `ExUnit.start()`, which is commonly done in `test/test_helper.exs`.
```elixir
defmodule ExampleTest do
  use ExUnit.Case
  doctest Example

  test "greets the world" do
    assert Example.hello() == :world
  end
end
```
```elixir
# File: assertion_test.exs

# 1) Start ExUnit.
ExUnit.start()

# 2) Create a new test module (test case) and use "ExUnit.Case".
defmodule AssertionTest do
  # 3) Notice we pass "async: true", this runs the test case
  #    concurrently with other test cases. The individual tests
  #    within each test case are still run serially.
  use ExUnit.Case, async: true

  # 4) Use the "test" macro instead of "def" for clarity.
  test "the truth" do
    assert true
  end
end
```
To run the tests above, run the file using `elixir` from the command line. Assuming you named the file `assertion_test.exs`, you can run it as:
```elixir
elixir assertion_test.exs
```
Some of the common functions are given below:
* `configuration()` - returns ExUnit configuration.

* `configure(options)` - Configures ExUnit. The following options are supported-
   * `:as_receive_timeout`
   * `:autorun`
   * `:capture_log`
   * `:colors`
   * `:exclude`
   * `:formatters`
   * `:include`
   * `:max_cases`
   * `:module_load_timeout`
   * `:refute_receive_timeout`
   * `:seed`
   * `:slowest`
   * `:stacktrace_depth`
   * `:timeout`
   * `:trace`

  More information about these options can be found at [ExUnit](https://hexdocs.pm/ex_unit/ExUnit.html).

* `run()` - Runs the tests. It is invoked automatically if ExUnit is started using `start/1`. It returns a map containing the total number of tests, the number of failures and the number of skipped tests.

* `start(options \\ [])` - Starts ExUnit and automatically runs tests right before the VM terminates. It accepts a set of options to configure
### Case, Callbacks and Assertions
See [ExUnit.Case](https://hexdocs.pm/ex_unit/ExUnit.Case.html#content) and [ExUnit.Callbacks](https://hexdocs.pm/ex_unit/ExUnit.Callbacks.html#content) for more information about defining test cases and setting up callbacks.

The [ExUnit.Assertions](https://hexdocs.pm/ex_unit/ExUnit.Assertions.html#content) module contains a set of macros to generate assertions with appropriate error messages.