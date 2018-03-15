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

The functionality of a Station in the application is modelled as a Finite State Machine, with predefined states and transitions. The following code outline aims at laying out the FSM functionality of the Station module.

### Station State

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

## FSM Structure
We can visualize the FSM as follows:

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

The [station FSM](https://github.com/prasadtalasila/TransportScheduler/wiki/Station-FSM) page contains more information about the state machine used in station process.


### Query Format
Addition of qid: ```qid``` or query_id is an element that has been added to the query map as:
```elixir
query = [%{qid: "0300", src_station: 0, dst_station: 3, day: 0, arrival_time: 0, end_time: 67_000}]
```
The qid would be used to help identify a query uniquely.