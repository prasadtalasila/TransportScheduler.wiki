Mocks are simulated entities that mimic the behaviour of real entities in controlled ways. For defining concurrent mocks in Elixir we use the library [Mox](https://hexdocs.pm/mox/Mox.html) which follows the following principles-
* No ad-hoc mocks. Only mocks based on behaviours can be created.
* No dynamic generation of modules during tests. Mocks are preferably defined in `test_helper.exs` or in a `setup_all` block and not per test.
* Concurrency support. Tests using the same mock can still use `async: true`.
* Rely on pattern matching and function clauses for asserting on the input instead of complex expectation rules.

Let's say we have a calculator behaviour-
```elixir
defmodule Calculator do
    @callback add(integer(), integer()) :: integer()
    @callback mult(integer(), integer()) :: integer()
end
```
To mock the calculator behaviour during tests, we define the mock, usually in your `test_helper.exs`:
```elixir
Mox.defmock(CalcMock, for: Calculator)
```
Once the mock is defined, we pass it to the system under the test. If the system under test relies on application configuration, we set it before the tests start to keep the async property. Usually in config files:
```elixir
config :calculator, CalcMock
```
Now while writing tests, we can define expectations and verify them:
```elixir
use ExUnit.Case, async: true

import Mox

# Make sure mocks are verified when the test exits
setup :verify_on_exit!

test "invokes add and mult" do
  MyApp.CalcMock
  |> expect(:add, fn x, y -> x + y end)
  |> expect(:mult, fn x, y -> x * y end)

  assert MyApp.CalcMock.add(2, 3) == 5
  assert MyApp.CalcMock.mult(2, 3) == 6
end
```
All expectations are defined based on the current process. This means multiple tests using the same mock can still run concurrently.

Some of the common functions are - 
* `allow(mock, owner_pid, allowed_pid)` - It allows other processes to share expectations and stubs defined by owner process.
```elixir
# To allow child_pid to call any stubs or expectations defined for MyMock
allow(MyMock, self(), child_pid)
```

* `defmock(name, options)` - Defines a mock with the given name `:for` the given behaviour.
```elixir
Mox.defmock(MyMock, for: MyBehaviour)
```

* `expect(mock, name, n \\ 1, code)` - Defines that the name in mock with arity given by `code` will be invoked `n` (1 by default) times.
```elixir
expect(MyMock, :add, 5, fn x, y -> x + y end) 
```

* `stub(mock, name, code)` - Defines that the `name` in `mock` with arity given by `code` can be invoked zero or many times. This is the opposite to expectations since stubs are never verified.

Note that, if expectations and stubs are defined for the same function and arity, the stub is invoked only after all expectations are fulfilled.
```elixir
# To allow MyMock.add/2 to be called any number of times
stub(MyMock, :add, fn x, y -> x + y end) # stub/3 will overwrite any previous calls to stub/3
```

* `verify!()` - Verifies that all expectations set by the current process have been called.

* `verify!(mock)` - Verifies that all expectations in `mock` have been called.

* `verify_on_exit!(context \\ %{})` - Verifies the current process after it exits.

* `set_mox_from_context(context)` - Chooses the Mox mode based on context. When `async: true` is used the mode is `:private`, otherwise `:global` is chosen.
```elixir
setup :set_mox_from_context
```

* `set_mox_global(context \\ %{})` - Sets the Mox to global mode, where mocks can be consumed by any process.
```elixir
setup :set_mox_global
```

* `set_mox_private(context \\ %{})` - Sets the Mox to private mode, where mocks can be set and consumed by the same process unless other processes are explicitly allowed.
```elixir
setup :set_mox_private
```
**NOTE**: In this project, we don't use Mox in global mode, instead we set the Mox to process private mode. 

Hence, in this project we use - 
```elixir
setup :set_mox_private
```
If we want to share a mock with another process during testing we use `allow(mock, owner_pid, allowed_pid)`.
### Additional Resources
* Article by Martin Fowler on [Mocks Aren't Stubs](https://martinfowler.com/articles/mocksArentStubs.html) 
* [Test-driven development](https://en.wikipedia.org/wiki/Test-driven_development#Fakes,_mocks_and_integration_tests)