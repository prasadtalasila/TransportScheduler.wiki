The tests for the Station module in for TS-v1.0-alpha were made using the TDD model for Elixir. The dependencies used were ExUnit and Mox.

#### Mox
Mox is a library for defining concurrent mocks in Elixir. It follows the following principles.

1. No ad-hoc mocks. You can only create mocks based on behaviours.
2. No dynamic generation of modules during tests. Mocks are preferably defined in your test_helper.exs or in a setup_all block and not per test.
3. Concurrency support. Tests using the same mock can still use async: true.
4. Rely on pattern matching and function clauses for asserting on the input instead of complex expectation rules.

Roughly speaking elixir behaviours can be said to analogous to java interfaces. Behaviours consists of function declarations without the implementation. They can be said to define a contract that any module implementing that behaviour should adhere to.

For example

```elixir
defmodule TS.Registry do
  @callback lookup_code( String.t() ) :: pid()
  @callback check_active( map() ) :: boolean()
end
```

To define a mock based on a behaviour say TS.Registry
```elixir
Mox.defmock(MockRegistry, for: TS.Registry)
```

It is recommended that the definition of a Mock is done either in ```test_helper.exs``` or the ```setup_all/0``` block of the tests.

To use the Mocks in the tests
```elixir
import Mox
test "invokes add and mult" do
  test_proc = self()

  MockRegistry
  |> expect(:check_active, fn x -> true end)
  |> expect(:check_active,2, fn x ->  false end)

  assert MockRegistry.lookup("a") == true
  assert MockRegistry.lookup("a") == false
  assert MockRegistry.lookup("a") == false
end
```

One can define expectation on the Mock using expect.
```
expect(mock, name, n \\ 1, code)
    Defines that the name in mock with arity given by code will be invoked n times
```


For functionality similiar to a stub one can use

```
stub(mock, name, code)
    Defines that the name in mock with arity given by code can be invoked zero or many times
```

For a more detailed overview on the functionality of Mox refer to [https://hexdocs.pm/mox/Mox.html](https://hexdocs.pm/mox/Mox.html).

MockRegister and MockCollector are the mocks created for TS.Registry and TS.Collector respectively.

#### Queries and States:
The queries and states in most of the tests are initialised to a bare minimum. 

The queries are set to: 
```query = [%{src_station: 0, dst_station: 1, day: 0, arrival_time: 0}]```. 
The ```src_station``` and ```dst_station``` are set to 0 and 1, which are simplistic conventions throughout the tests. The ```day``` and ```arrival_time``` are set so as to support a simplistic itinerary.

The states are initialised by the ```StationStruct``` module, which takes a fairly large number of variables to keep track of the state of the station, and a typical state of a station can get large depending on the schedule. We initialise some variables in the StationStruct, so as to meet the necessities in the assertions. Following is the StationStruct we have used as a simplistic convention:

```
stationState = %StationStruct{loc_vars: %{"delay": 0.38,
			"congestion": "low", "disturbance": "no"},
			schedule: [%{vehicleID: "100", src_station: 1, mode_of_transport: "bus", 
			dst_station: 2, dept_time: 25000, arrival_time: 35000}], 
			congestion_low: 4, choose_fn: 1}
``` 
The itineraries are set according to the needs of the tests.

Detailed description of each test is given below:

#### Test 1: Storing the given state
- Arrange: Start a supervised Station process having pid as ```station``` with the station state.
- Act: The state of the station is represented by a StationStruct.
- Assert: Assert the value of several of the new variables which were updated earlier, such as ```delay```. 
The ```congestion_delay``` is calculated using a function, and so testing if it is calculated correctly is a good way of testing this functionality. The function used here is ```Station.get_vars/1```.
- Tear-down: As it is a supervised process, the tear-down is done automatically, and the Station process is stopped when the test is finished.

#### Test 2: Retrieving the given state
- Arrange: Start a supervised Station process having pid as ```station``` with the station state.
- Act: The StationStruct here is kept different than that in test 1 for better testing purposes.
- Assert: Assert the value of several of the updated variables in the state. The function ```Station.get_vars/1``` is tested more comprehensively.
- Tear-down: As it is a supervised process, the tear-down is done automatically, and the Station process is stopped when the test is finished.

#### Test 3: Updating the given state
- Arrange: Start a supervised Station process having pid as ```station``` with the station state.
- Act: Update the state using ```Station.update/2```. 
- Assert: Assert the value of several of the updated variables in the state. The function ```Station.get_vars/1``` is used.
- Tear-down: As it is a supervised process, the tear-down is done automatically, and the Station process is stopped when the test is finished.

The tests for the Station module are expressed in the Arrange, Act, Assert and Tear down format

#### Test 4. Receive an itinerary search query

- Arrange: Create a station process with the required station state and define the mocked modules 
  
- Act: Send a query to the station process.  
  
- Assert: Assert that the mocked function calls are invoked. (The mock function sends a message to test process on invocation)  
  
- Tear down: Kill The Station process.

#### Test 5. Send completed search query to neighbours

- Arrange: Create a station and a neighbour station process with the required station states and define the mocked modules 
  
- Act: Send a partially processed query to the station process.  
  
- Assert: Assert that the neighbour station queries the mocked modules. (The mock function sends a message to test process on invocation)  
  
- Tear down: Kill The Station and neighbour station process.

#### Test 6. Does not forward itineraries with potential self-loops
- Arrange: Create a station and a neighbour station process with the required station states and define the mocked modules 
  
- Act: Send a partially processed query (that will lead to a self loop) to the station process.  
  
- Assert: Assert that the neighbour station does not query the mocked modules. ( If the query is not passed to the neighbour then the neighbour will not query the Mock modules. )  
  
- Tear down: Kill The Station and neighbour station process.

#### Test 7. Does not forward stale queries
- Arrange: Create a station and a neighbour station process with the required station states and define the mocked modules 
  
- Act: Send a partially processed query (that has gone stale) to the station process.  
  
- Assert: Assert that the neighbour station does not query the mocked modules.
  
- Tear down: Kill The Station and neighbour station process.

#### Test 8. Does not forward incorrect queries
- Arrange: Create a station and a neighbour station process with the required station states and define the mocked modules 
  
- Act: Send an incorrect partially processed query (eg: query that should've been forwarded to station x arriving at station y) to the station process.  
  
- Assert: Assert that the neighbour station does not query the mocked modules.
  
- Tear down: Kill The Station and neighbour station process.

#### Test 9. No query is forwarded from a Station with no viable paths (no viable neighbouring station)
- Arrange: Create a station and a Mock neighbour station process with the required station states and define the mocked modules 

- Act: Send a partially processed query to the station process. 

- Assert: Assert that the Mock neighbour station does not receive any forwarded itinerary.

- Tear down: Kill The Station and Mock neighbour station process.

#### Test 10. The correct itinerary is forwarded to the next station
- Arrange: Create a station and a Mock neighbour station process with the required station states and define the mocked modules 
  
- Act: Send a partially processed query to the station process.  
  
- Assert: Assert that the Mock neighbour station receives the correct itinerary
  
- Tear down: Kill The Station and Mock neighbour station process.

#### Test 11. The correct itinerary is forwarded to the next station with the updated day.
- Arrange: Create a station and a Mock neighbour station process with the required station states and define the mocked modules 
  
- Act: Send a partially processed query to the station process.  
  
- Assert: Assert that the Mock neighbour station receives the correct itinerary with the correct updated day value.
  
- Tear down: Kill The Station and Mock neighbour station process.

#### Test 12. Does not forward incorrect queries
- Arrange: Create a station process with the required station states and define the mocked modules 
  
- Act: Send a terminal partially processed query (eg: query is sent to the destination station) to the station process.  
  
- Assert: Assert that the Mock Query Collector receives the correct itinerary.
  
- Tear down: Kill The station process.

#### Test 13: Consumes a rapid stream of input queries
This test aims at checking if the message queue of the station under test gets empty eventually after a stipulated amount of time. 
- Arrange: We send a set query to a station, which is started in a supervised environment and initialised by a particular StationStruct (see the section on Queries and States). We expect the Registry to be active for this test, and hence the ```MockRegister``` is used to check for this.
- Act: We send query repeatedly to the station using a function ```send_message/3``` which takes the number of queries to send at a time and uses the ```Station.send_to_station/2``` function to send the message to the station. We then wait for 1000 milliseconds (1 second).
- Assert: We use the erlang function ```process_info/2``` to check on the length of the message queue after 1 second and assert that it is equal to zero. 
This process is carried out for 1000, 10000 and 1000000 messages respectively.
- Tear-down: As it is a supervised process, the tear-down is done automatically, and the Station process is stopped when the test is finished.