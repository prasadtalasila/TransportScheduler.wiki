Implementation details for the usage of Mox for testing can be found in [Station Tests](https://github.com/prasadtalasila/TransportScheduler/wiki/TS-v1.0-Station-Tests), so the content below will mainly cover the methodology used for testing.


#### Unit Testing for a Station
The Station here does not refer to the module station rather it refers to the **Station Process** that processes incoming itineraries and transforms/modifies the itinerary to and forwards it to another process. In the application all the core functionality of a Station is handled by Station.Fsm (a Finite State Machine module) and the Station module is just a wrapper around the Station.Fsm module.

Presently all the "unit" tests for a Station test the Station.Fsm and the Station module together (this contradicts the idea of unit testing, but is in the present stage due to a carryover from the older application architecture where the Station module was a GenStateMachine a GenServer like implementation with state machine functionality). This is marked for change in the future.

The majority of the unit tests for the Station assert on the correctness of the computation performed on the itinerary and it being handed over (by message passing) to the right neighbour (Station Process).

Hence the general format of most of the unit tests can be expressed as follows.

1. Creation of a Station Process with the required Station State.

2. A Query(s) to the Station process is sent via the Station GenServer API asynchronously.

3. A message is sent to the Station Process for the Station Process to terminate normally. This not being a forced shutdown will not interrupt the Station while it is processing the itinerary, hence the shutdown will occur only after the Station Process completes processing the query. This is done because we want to ensure that the Station has finished processing the query as if we assert while the Station is processing the query (the mock has not been called) then the test will give a false negative.  

4. The test process busy waits for the termination of the Test process.

5. The test process then asserts that the expectation defined by the mocks have been fulfilled. This is done via message passing. When the mock's function has been called it sends a message to the test process, hence allowing to assert on it. In some cases we want ensure that the function is not called  in that case we assert that we do not receive a message from the mock.

A sample code for outline for a unit test of station process is as follows.
```elixir
#Send query to station
Station.send_query(pid, itinerary)

#Stop station normally
Station.stop(pid)

#Wait for the Station process to terminate
wait_for_process_termination(pid)

assert_receive :query_forwarded
``` 
The `wait_for_process_termination(pid)` is a separate function to busy wait for termination of a process. The `wait_for_process_termination/1` can be implemented as given below.

```elixir
def wait_for_process_termination(pid) do
	if Process.alive?(pid) do
		:timer.sleep(10)
		wait_for_process_termination(pid)
	end
end
```

Note: Previously before Mox was available the tests were written with mocks made using GenServer or the :erlang.trace function to track message passing within processes. This introduced additional boilerplate code, hence the tests were rewritten to use Mox.

Note (Regarding the use of verify) : We can use verify!/1 to verify that all the expectations have been fulfilled but in case of negative testing where we want to assert that the mock is not queried the function would throw an exception. In this case we would have to assert that an exception has been raised. It would be preferred to have refute verify instead. If such a functionality becomes available in Mox in a future release, then verify would be used over message passing.


### References

1. [Separation of unit and integration tests](https://spin.atomicobject.com/2018/10/22/elixir-test-multiple-environments/)