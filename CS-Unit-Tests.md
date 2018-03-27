Testing is an important part of developing software. Unit testing is a level of software testing where individual units/ components of a software are tested. [ExUnit](https://hexdocs.pm/ex_unit/ExUnit.html) is the unit testing framework for Elixir.

Tests are implemented as Elixir scripts so we use the `.exs` file extension. Before we can run our tests we need to start ExUnit with `ExUnit.start()`, which is commonly done in `test/test_helper.exs`.

A typical `test_helper.exs` looks like - 
```elixir
ExUnit.start() # To start ExUnit

Mox.defmock(MockCollector, for: Station.Collector)
Mox.defmock(MockRegister, for: Station.Registry)
Mox.defmock(MockStation, for: Station.StationBehaviour)

# In case we want to exclude some particular tests
# Here, all tests with tag `:slow` are skipped.
ExUnit.configure exclude: [:slow]
```
```elixir
defmodule ExampleTest do
  use ExUnit.Case
  doctest Example

  test "greets the world" do
    assert(Example.hello() == :world)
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
    assert(true)
  end
end
```
To run the tests above, run the file using `elixir` from the command line. Assuming you named the file `assertion_test.exs`, you can run it as:
```elixir
elixir assertion_test.exs
```
Some of the common functions are given below:
* `configuration()` - returns ExUnit configuration.

* `run()` - Runs the tests. It is invoked automatically if ExUnit is started using `start/1`. It returns a map containing the total number of tests, the number of failures and the number of skipped tests.

* `start(options \\ [])` - Starts ExUnit and automatically runs tests right before the VM terminates. It accepts a set of options to configure
### Assertions
This module contains a set of assertion functions that are imported by default into the test cases.
Some of the commonly used functions are given below-

* `assert(assertion)` - asserts its argument is a value which is `true`.
```elixir
assert(1 + 2 + 3 + 4 > 15)     
** (ExUnit.AssertionError) 
Assertion with > failed
code:  assert 1 + 2 + 3 + 4 > 15
left:  10
right: 15

assert('a' = 'b') 
** (ExUnit.AssertionError) 
match (=) failed
code:  assert 'a' = 'b'
right: 'b'
```
* `assert(value, message)` - asserts `value` is `true`, otherwise `message` is displayed.
```elixir
assert(false, "the value is false")
** (ExUnit.AssertionError) 
the value is false

assert(true, "the value is true") # true
```
* `assert_in_delta(value1, value2, delta, message \\ nil)` - Asserts that `value1` and `value2` do not differ by more than `delta`. Useful when dealing with floating point numbers.
```elixir
assert_in_delta(1.1, 1.5, 0.2)
** (ExUnit.AssertionError) 
Expected the difference between 1.1 and 1.5 (0.3999999999999999) to be less than or equal to 0.2

assert_in_delta(10, 15, 5) # true (The difference is inclusive, therefore difference equal to delta will also pass)
```
* `assert_raise(exception, function)` - asserts the `exception` is raised during the `function` execution. Returns the rescued exception, fails otherwise.
```elixir
assert_raise(ArithmeticError, fn -> 1 + "test" end)
%ArithmeticError{message: "bad argument in arithmetic expression"}

assert_raise(ArithmeticError, fn -> 1 + 2 end)
** (ExUnit.AssertionError) 
Expected exception ArithmeticError but nothing was raised
```
* `assert_raise(exception, message, function)` - Asserts the `exception` is raised during `function` execution with the expected `message` (can be a String or a Regex). Returns the rescued exception, fails otherwise.
```elixir
assert_raise(ArithmeticError, "Arithmetic Error", fn -> 1 + "test" end)
** (ExUnit.AssertionError) 
Wrong message for ArithmeticError
     expected:
       "Arithmetic Error"
     actual:
       "bad argument in arithmetic expression"

assert_raise(ArithmeticError, "bad argument in arithmetic expression", fn -> 1 + "test" end)
%ArithmeticError{message: "bad argument in arithmetic expression"}

assert_raise(RuntimeError, ~r/today's lucky number is 0.*/, fn -> raise "today's lucky number is 0.2937005304886062!" end)
%RuntimeError{message: "today's lucky number is 0.2937005304886062!"}
```
* `assert_receive(pattern, timeout \\ Application.fetch_env!(:ex_unit, :assert_receive_timeout), failure_message \\ nil)` - asserts that a message matching the `pattern` was or going to be received within the `timeout` period in milliseconds. Default timeout is 100 milliseconds.

```elixir
assert_receive(:hello, 20000)
** (ExUnit.AssertionError) 
No message matching :hello after 20000ms.
     The process mailbox is empty.
```
* `assert_received(pattern, failure_message \\ nil)` - asserts that a message matching `pattern` was received and is in the current process' mailbox. The timeout is set to 0.
```elixir
assert_received(:hello)
** (ExUnit.AssertionError) 
No message matching :hello after 0ms.
     The process mailbox is empty.

send(self(), :hello) #:hello
assert_received(:hello) #:hello

#We can also match against specific patterns
send(self(), {:hello, "world"}) # {:hello, "world"}
assert_received({:hello, _}) #{:hello, "world"}
```
* `refute(assertion)` - asserts that the expression is either `false` or `nil`.
```elixir
age = 17 #17
refute(age < 0) #false
refute(age > 0)
** (ExUnit.AssertionError) 

Refute with > failed
code:  refute age > 0
left:  17
right: 0
```
* `refute(value, message)` - asserts that the value is nil or false.
```elixir
refute(false, "Message not displayed") #false

refute(true, "Message displayed")
** (ExUnit.AssertionError) 
Message displayed
```
* `refute_in_delta(value1, value2, delta, message \\ nil)` - asserts `value1` and `value2` are not within `delta`. 
```elixir
refute_in_delta(1.1, 1.2, 0.2)
** (ExUnit.AssertionError) 
Expected the difference between 1.1 and 1.2 (0.09999999999999987) to be more than 0.2

refute_in_delta(10, 15, 2) #false
```
* `refute_receive(pattern, timeout \\ Application.fetch_env!(:ex_unit, :refute_receive_timeout), failure_message \\ nil)` - asserts that a message matching `pattern` was not received within the `timeout` period(milliseconds).
```elixir
refute_receive(:bye, 1000) #false

send(self(), :bye) # :bye
refute_receive(:bye, 1000)
** (ExUnit.AssertionError) 
Unexpectedly received message :bye (which matched :bye)
```
* `refute_received(pattern, failure_message \\ nil)` - asserts a message matching `pattern` was not received. Timeout is set to 0.
```elixir
send(self(), :hello) # :hello
refute_received(:bye) #false

send(self(), :hello) # :hello
refute_received(:hello, "Message to be displayed")
** (ExUnit.AssertionError) 
Message to be displayed
```
For more information on the use of assertions for testing, visit [ExUnit.Assertions](https://hexdocs.pm/ex_unit/ExUnit.Assertions.html#content).

### CaptureIO
Functionality to capture IO for testing.

`capture_io(fun)` - Captures IO generated when evaluating `fun`. Returns the binary which is the captured output.
```elixir
import ExUnit.CaptureIO

capture_io(fn -> IO.write "john" end) #"john"

capture_io("this is the input", fn -> input = IO.gets ">"; IO.write input end) == ">this is the input"
#true
```
For more information, click [ExUnit.CaptureIO](https://hexdocs.pm/ex_unit/ExUnit.CaptureIO.html#content).
### CaptureLog
Functionality to capture logs for testing.

`capture_log(opts \\ [], fun)` - Captures Logger messages generated when evaluating `fun`. It mutes the `:console` backend and captures any log messages sent to Logger from the calling processes.
```elixir
import ExUnit.CaptureLog
require Logger

capture_log(fn -> Logger.error "log message" end)
"\e[31m\n19:03:52.819 [error] log message\n\e[0m"
```
For more information, click [ExUnit.CaptureLog](https://hexdocs.pm/ex_unit/ExUnit.CaptureLog.html#content).

### Case
Helpers for defining test cases. This module must be used in other modules as a way to configure and prepare them for testing. 

Provides the option of `:async` to configure this specific test case to run in parallel with other test cases. Defaults to `false`. The usage is illustrated below-
```elixir
defmodule AssertionTest do
   # Use the module
   use ExUnit.Case, async: true

   # The "test" macro is imported by ExUnit.Case
   test "always pass" do
     assert(true)
   end
 end
```
Some of the functions of ExUnit.Case module are given below-
* `describe(message, list)` - Describes tests together. 
```elixir
defmodule StringTest do
  use ExUnit.Case, async: true

  describe "String.capitalize/1" do
    test "first grapheme is in uppercase" do
      assert(String.capitalize("hello") == "Hello")
    end

    test "converts remaining graphemes to lowercase" do
      assert(String.capitalize("HELLO") == "Hello")
    end
  end
end
```
When using Mix, we can run all the tests in a describe block by-
```elixir
mix test --only describe:"String.capitalize/1"
```
Note that describe blocks cannot be nested.
* `test(message)` - Defines a not implemented test with a string.The resulting test will always fail and print "Not implemented" error message.
```elixir
test "this will be a test in future"
```
* `test(message, var \\ quote() do _ end, contents)` - Defines a test with a string. It automatically inserts the atom `:ok` as the last line of the test, therefore, a passing test always returns `:ok`. This also forces Elixir to not tail call optimize the test and therefore avoids hiding lines from the backtrace.
```elixir
test "true is equal to true" do
  assert(true == true)
end
```
For more information, click [ExUnit.Case](https://hexdocs.pm/ex_unit/ExUnit.Case.html#content).
### Callbacks
Defines ExUnit callbacks. This module mainly defines both `setup` and `setup_all` callbacks.

The `setup_all` callbacks are invoked only once per module, before any test runs, while all `setup` callbacks are run before each test. Failures in `setup` and `setup_all` will stop all remaining setup callbacks from executing. Also, `setup_all` callbacks run in a separate process per module, while all `setup` callbacks run in the same process as the test itself.

Some of the functions are given as follows-
* `on_exit(name_or_ref \\ make_ref(), callback)` - defines a callback that runs once the test exits. `callback` is a function that receives no arguments and runs in a separate process than the caller.
* `setup(block)` - defines a callback to be run before each test in a case.
```elixir
setup :clean_up_tmp_directory
```
* `setup(var, block)` - defines a callback to be run before each test in a case.
```elixir
setup context do
  [conn: Plug.Conn.build_conn()]
end
```
* `setup_all(block)` - defines a callback to be run before all tests in a case.
```elixir
setup_all :clean_up_tmp_directory
```
* `setup_all(var, block)` - defines a callback to be run before all tests in a case.
```elixir
setup_all context do
  [conn: Plug.Conn.build_conn()]
end
```
For more information, click [ExUnit.Callbacks](https://hexdocs.pm/ex_unit/ExUnit.Callbacks.html#content).

### Code Snippets
Some of the snippets from the code base, which use the above described modules are given below-
```elixir
use ExUnit.Case, async: true
# async: true, runs the test case concurrently with other test cases, however, individual tests within each test case are still run serially.
```
```elixir
setup_all do
    Mox.defmock(MockCollector, for: Collector)
    Mox.defmock(MockRegister, for: Registry)
    Mox.defmock(MockStation, for: StationBehaviour)
    :ok
end
# The above code is run before all tests in the case. Uses the ExUnit.Callbacks module.
```
```elixir
assert(Station.get_timetable(pid) == schedule)
# if Station.get_timetable(pid) is equal to the schedule then true is returned, however, if they are not equal an ExUnit.AssertionError is raised.
# Uses the ExUnit.Assertions module.
```
```elixir
test "Check compute_congestion_delay1" do
    delay = 10
    factor = 0.5
    cd = Station.Functions.compute_congestion_delay1(delay, factor)
    assert(cd == 5.0)
end
# Defines a test with the string "Check compute_congestion_delay1". Uses the ExUnit.Case and ExUnit.Assertions modules.
```
### References:
[ExUnit Cheatsheet](http://blog.lucidsimple.com/2016/01/31/exunit-cheat-sheet.html#tags)    
https://littlelines.com/blog/2017/11/06/exunit-quick-reference    
https://elixirforum.com/t/testing-a-mix-app-with-exunit-changing-config-values-set-at-compile-time/3594/5    
http://blog.lucidsimple.com/2016/01/31/exunit-cheat-sheet.html    