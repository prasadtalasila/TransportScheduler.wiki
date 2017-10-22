The tests for the Station module in for TS-v1.0-alpha were made using the TDD model for Elixir. The dependencies used were ExUnit and Mox. 

MockRegister and MockCollector are the mocks created for TS.Registry and TS.Collector respectively.

##### Queries and States:
The queries and states in most of the tests are initialised to a bare minimum. 

The queries are set to: 
```query = [%{src_station: 0, dst_station: 1, day: 0, arrival_time: 0}]```. 
The ```src_station``` and ```dst_station``` are set to 0 and 1, which are simplistic conventions throughout the tests. The ```day``` and ```arrival_time``` are set so as to support a simplistic itinerary.

The states are initialised by the ```StationStruct``` module, which takes a fairly large number of variables to keep track of the state of the station, and a typical state of a station can get large depending on the schedule. We initialise some variables in the StationStruct, so as to meet the necessities in the assertions. Following is the StationStruct we have used as a simplistic convention:

```stationState = %StationStruct{loc_vars: %{"delay": 0.38,
			"congestion": "low", "disturbance": "no"},
			schedule: [%{vehicleID: "100", src_station: 1, mode_of_transport: "bus", 
			dst_station: 2, dept_time: 25000, arrival_time: 35000}], 
			congestion_low: 4, choose_fn: 1}
``` 
The itineraries are set according to the needs of the tests.

Detailed description of each test is given below:

### Test 1: Storing the given state
#### Arrange: Start a supervised Station process having pid as ```station```.
#### Act: Update the state of the station by using the function ```Station.update/2```. The state of the station is represented by a StationStruct.
#### Assert: Assert the value of several of the new variables which were updated earlier, such as ```delay```. 
The ```congestion_delay``` is calculated using a function, and so testing if it is calculated correctly is a good way of testing this functionality. The function used here is ```Station.get_vars/1```.
#### Tear-down: As it is a supervised process, the tear-down is done automatically, and the Station process is stopped when the test is finished.

### Test 2: Retrieving the given state
#### Arrange: Start a supervised Station process having pid as ```station```.
#### Act: Update the state of the station by using the function ```Station.update/2```. The StationStruct here is kept different than that in test 1 for better testing purposes.
#### Assert: Assert the value of several of the updated variables in the state. The function ```Station.get_vars/1``` is tested more comprehensively.
#### Tear-down: As it is a supervised process, the tear-down is done automatically, and the Station process is stopped when the test is finished.

### Test 3: Updating the given state
#### Arrange: Start a supervised Station process having pid as ```station```.
#### Act: The state of the station is set by a particular StationStruct (see the section on Queries and States) initially as in the previous tests, and then updated using ```Station.update/2```. 
#### Assert: Assert the value of several of the updated variables in the state. The function ```Station.get_vars/1``` is used.
#### Tear-down: As it is a supervised process, the tear-down is done automatically, and the Station process is stopped when the test is finished.

### Test 11: Consumes a rapid stream of input queries
This test aims at checking if the message queue of the station under test gets empty eventually after a stipulated amount of time. 
#### Arrange: We send a set query to a station, which is started in a supervised environment and initialised by a particular StationStruct (see the section on Queries and States). We expect the Registry to be active for this test, and hence the ```MockRegister``` is used to check for this.
#### Act: We send query repeatedly to the station using a function ```send_message/3``` which takes the number of queries to send at a time and uses the ```Station.receive_at_src/2``` function to send the message to the station. We then wait for 1000 milliseconds (1 second).
#### Assert: We use the erlang function ```process_info/2``` to check on the length of the message queue after 1 second and assert that it is equal to zero. 
This process is carried out for 1000, 10000 and 1000000 messages respectively.
#### Tear-down: As it is a supervised process, the tear-down is done automatically, and the Station process is stopped when the test is finished.