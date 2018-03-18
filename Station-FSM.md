# Station FSM

The functionality of a Station in the application is modelled as a Finite State Machine, with predefined states and transitions. The following following state diagram aims at laying out the FSM functionality of the Station.

## FSM Structure
We can visualize the FSM as follows:

[[/images/state_diagram.png|alt = Station State Diagram]]

<details><summary>PlantUML code for Station State Diagram</summary>
<pre>
@startuml
[*] -> start
start -down-> ready : input_data(station_data, dependency)
ready -right-> ready : update(new_station_data)
ready -down-> query_rcvd : query_input(itinerary)
query_rcvd -> ready : check_query_status \n  q_stat == :invalid || :collect
query_rcvd -left-> process_query : check_query_status \n q_stat == :valid
process_query -right-> ready : intialize
note right of query_rcvd : q_stat = query_status(station_data, dependency, itinerary)
@enduml
</pre>
</details>

An overview of the operations carried out in the FSM at each state is given below

#### 1. Start  
* The Station FSM starts in the start state. The input_data event that provides the station state as the input triggers a transition to the next state ready and the station state is stored as FSM data (while this can also be modelled as a part of the input to all follwing FSM events it makes the implementation more clear cut to store obligatory event inputs as FSM data).

#### 2. Ready  
* The ready state signals that the FSM is ready to process queries.

* On receiving an update query via the update event the Station State is updated in the FSM data.

* On receiving an itinerary query (a query to generate an itinerary following the query constraints) a transition to the state query_rcvd is triggered and the itinerary is stored as a part of the FSM data.

#### 3. Query_rcvd  
* This state signals that an itinerary query is available to be processed.

* On receiving a check_query_status event the query_status(station_vars, itinerary, dependency) function is invoked and depending on its return value the following state transitions occur.

    * :invalid -> ready (the query being processed is of invalid format hence is discarded)
    * :collect -> ready (the query received is terminal hence is sent to the query collector and the FSM return to the ready state)
    * :valid -> query_init (the query processed is of valid format hence can be processed further to generate valid itineraries to be sent to neighbouring stations)

#### 4. Query_init  
* This state signals that presently a valid query is available for processing.

* On the trigger of the initialize event the FSM generates valid itineraries to be sent to its neighbours (via functions available in the Itinerary module) and then queries the registry via registry.lookup_code/1 to obtain the instance ids of each of the neighbours and uses the send_query/2 function of the Station module to forward the computed itineraries to their respective neighbours.

* After the completion of the above tasks within intialize the FSM undergoes a transition back to the ready state.
  
---

### Station State
The state of the state machine would be represented by the following structures:

1. Schedule of transport vehicles departing from the station in the format of (vehicleID, src_station, dst_station, dept_time, arrival_time, mode_of_transport). For our case, src_station will be same with in a process representing a station, hence, can be ignored. All the variables are int type except for vehicleID and mode_of_transport. vehicleID and mode_of_transport are of string type.

2. Local variables representing the Station module are stored in an Elixir map, and these currently include 
* delay: value for average delay in seconds at the station,
* congestion_delay: computed value from delay and congestion, 
* congestion: can be "none", "low" or "high", and
* disturbance: "yes" or "no" for whether any disturbance is present. 

3. Mapping functions: These mapping functions translate one local variable to another one. For now, we have a mapping function from congestion to delay. 

Appropriate data structures must be chosen for storing state inside a station. Of all the local variables, schedule is the one that is likely to be most used. Schedule is most likely to contribute to 95% of all accesses to state variables. Of all the accesses to schedule data structure, 90% of the uses are for lookups and 10% are for updates of schedules. Also the schedules data structure must naturally represent the periodicity of a schedule at a station. This data structure is implemented as an elixir struct StationStruct.

The above mentioned State of the Fsm needs to be set by the Station GenServer process (Each Station Fsm will have a GenServer process attached to it through which it receives input).


### Query Format
```elixir
query = %Util.Query{
          qid: "0300",
          src_station: 1,
          dst_station: 3,
          arrival_time: 0,
          end_time: 999_999
        }
```
The ```qid``` would be used to help identify a query uniquely. The ```src_station``` and the ```dst_station``` fields hold the source and destination station codes respectively. ```arrival_time``` holds the time of arrival of the traveller at the source station while ```end_time``` denotes the latest by which the traveller must reach the destination station.
The query is forwarded to stations as a part of the itinerary.

### Preference Format
```elixir
preference = %util.Preference{day: 0, mode_of_transport: "bus"}
```
the field ```day``` denotes the present day of travel of the itinerary and ```mode_of_transport``` gives the preference for a particular mode of transport (if nil then no preference).

### Connection Format
```elixir
%Util.Connection{
          vehicleID: "100",
          src_station: 1,
          mode_of_transport: "bus",
          dst_station: 2,
          dept_time: 25_000,
          arrival_time: 35_000
}
```
A Connection represents a link between any two stations via a means of transport denoted by ```mode_of_transport```. Here VehicleID uniquely identifies each vehicle in the transport network.```dept_time``` denotes the time of departure of the vehicle from source station ```src_station``` and ```arrival_time``` denotes the time of arrival of the vehicle at ```dst_station```.

### Itinerary Format
```elixir
{%Util.Query{
  qid: "0300",
  src_station: 1,
  dst_station: 3,
  arrival_time: 0,
  end_time: 999_999
  },
  [
    %Util.Connection{
    vehicleID: "99",
    src_station: 1,
    mode_of_transport: "train",
    dst_station: 11,
    dept_time: 10_000,
    arrival_time: 20_000
    }
  ],
  %Util.Preference{day: 0}
}
```

The itinerary is essentially a 3 tuple consisting of the query, list of connection in the itinerary in LIFO order and the preference. It defines the format of the message that is passed between station to process intermediate (partially processed itineraries).

### StationStruct format

```elixir
station_state = %Util.StationStruct{
      loc_vars: %{delay: 0.38, congestion: "low", disturbance: "no"},
      schedule: [
        connection_1a,
        connection_1b,
        connection_2a,
        connection_2b,
        connection_3a,
        connection_3b
      ],
      station_number: 1,
      congestion_low: 4,
      choose_fn: 1
    }
```

The StationStruct is the data structure that is used to contain the state of a Station in the application.

---
### Performance  
the time complexity of processing an itinerary received at a station in big Oh notation is O(length of itinerary + length of schedule).

When a station receives an itinerary it can either be  
* Invalid:
    * ```query_status/3``` returns :invalid hence the processing is terminated at that point.
    * Since ```query_status/3``` runs in O(length of itinerary) (because it has to check for self loops in the itinerary by iterating over the itinerary route) the running time is O(length of itinerary).

* Terminal:
    * ```query_status/3``` return :collect which implies the itinerary has reached the final destination hence further processing stops at this point.
    * Similar to the case of an invalid query running time here will be O(length of itinerary).

* Valid:
    * The query being valid is processed further and used to generate valid itineraries to forward to its neighbours.
    * ```process_schedule/2``` generates the itineraries by iterating over the schedule hence it will have an O(length of schedule) runtime.
    * Since ```query_status/3``` was also called previously, the effective runtime is now O(length of itinerary + length of schedule)

Hence it can be concluded from the above 3 cases that a query is processed in O(length of itinerary + length of schedule). This even holds for the amortized running time as the majority of itineraries received by a Station will be valid non terminal queries.