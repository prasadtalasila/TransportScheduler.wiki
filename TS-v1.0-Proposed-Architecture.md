The architecture for TS-v1.0-alpha is a refactored version of the architecture of the previous version. There are a few changes in the modules and their interactions with each other. The architecture is described in detail below:

In this page all references to process do not refer to system processes rather they refer to elixir/erlang processes on the BeamVM.

## Stations:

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

The [station code outline page](https://github.com/prasadtalasila/TransportScheduler/wiki/Station-Code-Outline) contains more information about the state machine used in station process.

### Tests on Station
The tests for the Station module have been documented in [Station Tests For TS-v1.0-alpha](https://github.com/prasadtalasila/TransportScheduler/wiki/Station-Tests-for-TS-v1.0-alpha).


### Query Format
Addition of qid: ```qid``` or query_id is an element that has been added to the query map as:
```elixir
query = [%{qid: "0300", src_station: 0, dst_station: 3, day: 0, arrival_time: 0}]
```
The qid would be used to help identify a query uniquely.

---

## Input Parser

Next step is to parse the input text files. The files of interest are:

* Stations.txt - contains entries of the form "station_number station_name_string". See ref for sample format.
* Schedule.txt - has entries of the form (vehicleID, src_station, dst_station, dept_time, arrival_time, mode_of_transport). See ref for sample format.
* Local_variables.txt - has entries of the form (station, local_var1, val1, local_var2, val2, local_var3, val3). At present, the three local variables are always: delay, congestion and local_disturbance.

The input parser has to read these files into the RAM and keep the data in a proper form ready to hand over to the respective processes.


---

## Registry and Network Constructor

The Registry module is a behavior that the Network Constructor adopts. 

As in the previous architecture, we use the Network Constructor (NC) to construct and populate (with state) each station. The input parser needs to be used to construct proper state data structure. The NC keeps track of the mapping between a station number and its' corresponding process id. The schedule information read by input parser contains station numbers. The station numbers need to be updated with the corresponding process ids. After schedule is updated, each station process needs to get correct state from station constructor process via the GenServer.

The Registry behavior is adopted by maintaining ets tables that keep track of the queries and the spawned station processes. These include:
* Active stations table (station_code -> pid): It maps each station_code with the corresponding pid of the station, with the key as station_code.
* Active queries table (qid -> active -> qc_pid): For each query, it maps the qid of the query with a boolean variable field indicating if the query is active or inactive and to the pid of the corresponding pid of the query collector, with the key as qid.

---

## UC and UQC

The Update Controller (UC) and the User Query Controller (UQC) would be the APIs for the TransportScheduler app, which would handle the queries by the users. Any queries pertaining to the state of the stations would be handled by the UC, while any queries pertaining to the way the schedules would be executed would be handled by the UQC.

Queries from the user requesting updates in the schedules of the stations would also be handled by the UC.

---

## Query Collector

For each query there would be a corresponding query collector. The query collector collects any completed itineraries until a particular number of itineraries is reached. The query is then declared stale by the query collector, which it implements by changing the corresponding active entry in the Active queries table in the Registry.

The query collector then forwards all collected itineraries to the UQC.

---

## The Complete Application

The interactions of all modules are briefly described in the following diagram:

[[/images/architecture.png|alt = proposed-architecture-ts-v1.0-alpha]]

The application starts with the Network Constructor (NC) spawning all the stations and storing their codes and pids in the Active stations table. 

The user enters a query in the API. Following is the computation process for the query:

* If the query requests information or changes regarding a station process, it is handled by the UC. These can include:
1. Schedule: Getting a station's schedule, adding to a station's schedule, updating a station's schedule.
2. State: Getting a station's state, updating a station's state.
3. Create: Creating a new station.

* If the query requests a search on the schedules, it is handled by the UQC. The full process entails the following steps:
1. A Query Collector (QC) is spawned for the query, and the qid of the query, along with the pid of the query collector is stored in the Active query ets table in the NC along with the active field being marked as true.
2. The Registry looks up the corresponding process for the source station in the Active stations table, and hands over the query to it.
3. The query is forwarded to other stations, identified by the Time-Domain Dijkstra algorithm, and each station updates the itinerary it receives along the way.
4. The QC collects all completed itineraries, and declares the query stale after collecting a particular number of itineraries.
5. The itineraries are then forwarded to the NC.
6. The NC forwards the itineraries to the UQC.
7. The UQC forwards the results to the user. 