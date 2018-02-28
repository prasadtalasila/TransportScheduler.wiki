To describe:
* Station Behavior (in detail with code snippet)
* Implementation (contains Genserver summary)
* dependency diagram
* Station Struct, StationFsm, Query, Connection, Preference (summary)

Each station is to be allocated a dedicated process on BeamVM. Each station implements the state machine whose primary inputs are the following.

* User queries to be given by User Query Controller (UQC) process.
* Virtual vehicle arrivals at scheduled time periods.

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

### Tests on Station
The tests for the Station module have been documented in [Station Tests For TS-v1.0-alpha](https://github.com/prasadtalasila/TransportScheduler/wiki/Station-Tests-for-TS-v1.0-alpha).


### Query Format
Addition of qid: ```qid``` or query_id is an element that has been added to the query map as:
```elixir
query = [%{qid: "0300", src_station: 0, dst_station: 3, day: 0, arrival_time: 0, end_time: 67_000}]
```
The qid would be used to help identify a query uniquely.

