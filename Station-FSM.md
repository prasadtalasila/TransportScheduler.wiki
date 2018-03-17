Suggested outline:
* Station FSM
    * Summary
    * State diagram
    * Representation of state
* Data Structures
    * Connection
    * StationStruct
    * Query
    * Preference
    * Itinerary
    * Performance

---

The functionality of a Station in the application is modelled as a Finite State Machine, with predefined states and transitions. The following state diagram aims at laying out the FSM functionality of the Station.

## Finite State Machine (FSM)
We can visualize the station FSM as follows:

[[/images/state_diagram.png|alt = Station State Diagram]]

<details><summary>PlantUML code for Station State Diagram</summary>
<pre>
@startuml
[*] -> start
start -down-> ready : input_data(station_vars, registry, qc)
ready -left-> ready : update(new_vars)
ready -down-> query_rcvd : query_input(itinerary)
query_rcvd -> ready : check_query_status && query_status(station_vars, registry, itinerary) == :invalid | :collect
query_rcvd -down-> query_init : check_query_status && query_status(station_vars, registry, itinerary) == :valid
query_init -right-> ready : intialize
@enduml
</pre>
</details>


An overview of the operations carried out in different states of the FSM are given below.

#### _start_ state
The Station FSM starts in the start state. The input_data event that provides the station state as the input triggers a transition to the next state ready and the station state is stored as FSM data (while this can also be modelled as a part of the input to all follwing FSM events it makes the implementation more clear cut to store obligatory event inputs as FSM data).

#### _ready_ state  
The ready state signals that the FSM is ready to process queries.

On receiving an update query via the update event the Station State is updated in the FSM data.

On receiving an itinerary query (a query to generate an itinerary following the query constraints) a transition to the state query_rcvd is triggered and the itinerary is stored as a part of the FSM data.

#### _query_rcvd_ state  
This state signals that an itinerary query is available to be processed.

On receiving a check_query_status event the query_status(station_vars, itinerary, dependency) function is invoked and depending on its return value the following state transitions occur.

:invalid -> ready (the query being processed is of invalid format hence is discarded)
:collect -> ready (the query received is terminal hence is sent to the query collector and the FSM return to the ready state)
:valid -> query_init (the query processed is of valid format hence can be processed further to generate valid itineraries to be sent to neighbouring stations)

#### _query_init_ state  
This state signals that presently a valid query is available for processing.

On the trigger of the initialize event the FSM generates valid itineraries to be sent to its neighbours (via functions available in the Itinerary module) and then queries the registry via registry.lookup_code/1 to obtain the instance ids of each of the neighbours and uses the send_query/2 function of the Station module to forward the computed itineraries to their respective neighbours.

After the completion of the above tasks within intialize the FSM undergoes a transition back to the ready state.
  

## Station Data Structure
The state of the state machine would be represented by the following structures:

1. Schedule of transport vehicles departing from the station in the format of (vehicleID, src_station, dst_station, dept_time, arrival_time, mode_of_transport). For our case, src_station will be same with in a process representing a station, hence, can be ignored. All the variables are int type except for vehicleID and mode_of_transport. vehicleID and mode_of_transport are of string type.

2. Local variables representing the Station module are stored in an Elixir map, and these currently include 
* delay: value for average delay in seconds at the station,
* congestion_delay: computed value from delay and congestion, 
* congestion: can be "none", "low" or "high", and
* disturbance: "yes" or "no" for whether any disturbance is present. 

3. Mapping functions: These mapping functions translate one local variable to another one. For now, we have a mapping function from congestion to delay. 

Appropriate data structures must be chosen for storing state inside a station. Of all the local variables, schedule is the one that is likely to be most used. Schedule is most likely to contribute to 95% of all accesses to state variables. Of all the accesses to schedule data structure, 90% of the uses are for lookups and 10% are for updates of schedules. Also the schedules data structure must naturally represent the periodicity of a schedule at a station. This data structure is defined in a module StationStruct.

The above mentioned State of the Fsm needs to be set by the Station GenServer process (Each Station Fsm will have a GenServer process attached to it through which it receives input).


### Query Format
Addition of qid: ```qid``` or query_id is an element that has been added to the query map as:
```elixir
query = [%{qid: "0300", src_station: 0, dst_station: 3, day: 0, arrival_time: 0, end_time: 67_000}]
```
The qid would be used to help identify a query uniquely.
