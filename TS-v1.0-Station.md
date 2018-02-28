
Each station is to be allocated a dedicated process on BeamVM. Each station implements the state machine whose primary inputs are the following.

* User queries to be given by User Query Controller (UQC) process.
* Virtual vehicle arrivals at scheduled time periods.

### Station State

The state of the state machine would be represented by the following structures:

1. Schedule of transport vehicles departing from the station in the format of (vehicleID, src_station, dst_station, dept_time, arrival_time, mode_of_transport). For our case, src_station will be same with in a process representing a station, hence, can be ignored. All the variables are int type except for vehicleID and mode_of_transport. vehicleID and mode_of_transport are of string type.

2. Local variables representing the Station module are stored in an Elixir map, and these currently include 
* delay: value for average delay in seconds at the station,
* congestion_delay: computed value from delay and congestion, 
* congestion: can be "none", "low" or "high", and
* disturbance: "yes" or "no" for whether any disturbance is present. 

3. Mapping functions: These mapping functions translate one local variable to another one. For now, we have a mapping function from congestion to delay. 

The above mentioned State of the station (process) needs to be set by the station(process) creator. We must have one module representing all the code required for properly representing one station. This module gets reused a lot by a much higher-level module to create a station graph. The process must be able to receive state from the creating process through GenServer. It is appropriate to create one GenServer for one station graph.

Appropriate data structures must be chosen for storing state inside a station. Of all the local variables, schedule is the one that is likely to be most used. Schedule is most likely to contribute to 95% of all accesses to state variables. Of all the accesses to schedule data structure, 90% of the uses are for lookups and 10% are for updates of schedules. Also the schedules data structure must naturally represent the periodicity of a schedule at a station. This data structure is defined in a module StationStruct.

### Dependency Injection

To decouple the station for its various dependencies all dependency modules have to be explicitly passed to the Station at the time of initialization. This helps in giving a more logical and independent view of the station functionality while facilitating a more streamlined testing paradigm.


### Station Design in UML
The functioning of the status can be better understood by the following sequence and State diagrams.
[[/images/station_sequence_diagram.png|alt = Station Sequence Diagram]]

<details><summary>PlantUML code for Station Sequence Diagram</summary>
<pre>
@startuml
actor S as "Message Source"
S -> Station: send_query(station, itinerary)
Station -> "query lookup table" as QLT: check_active(query)
Station <-- QLT
alt query_status(query, station_state) == :valid
loop for all destinations in schedule && stop_function() == false
opt check_feasibility(connection) && check_preferences() && !neighbour_map[connection.dst_station] 
Station -> "Station lookup Table" as SLT:lookup_code(connection.dst_station)
Station <-- SLT
Station -> Neighbour: send_query(neighbour, computed_itinerary)
end
end
else :invalid
else :collect
Station -> QueryCollector: collect(computed_itinerary)
end
@enduml
</pre>
</details>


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
query_init -down-> query_fulfilment_check : intialize
query_fulfilment_check -down-> compute_itinerary : check_stop && stop_fn() == true
query_fulfilment_check -down-> ready : check_stop && stop_fn() == false
compute_itinerary -> query_fulfilment_check : check_stop
@enduml
</pre>
</details>

The [station FSM](https://github.com/prasadtalasila/TransportScheduler/wiki/Station-FSM) page contains more information about the state machine used in station process.

### Tests on Station
The tests for the Station module have been documented in [Station Tests For TS-v1.0-alpha](https://github.com/prasadtalasila/TransportScheduler/wiki/Station-Tests-for-TS-v1.0-alpha).


### Query Format
Addition of qid: ```qid``` or query_id is an element that has been added to the query map as:
```elixir
query = [%{qid: "0300", src_station: 0, dst_station: 3, day: 0, arrival_time: 0, end_time: 67_000}]
```
The qid would be used to help identify a query uniquely.

