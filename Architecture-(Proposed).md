## Proposed Architecture for TS-v1.0-alpha:  

The architecture for TS-v1.0-alpha is a refactored version of the architecture of the previous version. There are a few changes in the modules and their interactions with each other. The architecture is described in detail below:

### Stations:

Each station is to be allocated a dedicated thread on BeamVM. Each station implements the state machine whose primary inputs are the following.

* User queries to be given by User Query Controller (UQC) thread.
* Virtual vehicle arrivals at scheduled time periods.

The state of the state machine would be represented by the following structures:

1. Schedule of transport vehicles departing from the station in the format of (vehicleID, src_station, dst_station, dept_time, arrival_time, mode_of_transport). For our case, src_station will be same with in a process representing a station, hence, can be ignored. All the variables are int type except for vehicleID and mode_of_transport. vehicleID and mode_of_transport are of string type.

2. Local variables representing a data structure of all possible variables with their corresponding values. For example, we can have a structure with three variables delay, congestion and local_disturbance.
```
   struct {
        int delay;
        String congestion; //values - none, low, medium, high
        String local_disturbance; //values - none, strike, shutdown
   }
```

This structure can have more local variables in future. At present, we read the local variables from csv file in the format: (station, local_var1, val1, local_var2, val2,...). The number of local variables can change from one line to next. But, we can start with an assumption of exactly three local variables per line. 

3. Mapping functions: These mapping functions translate one local variable to another one. For now, we have a mapping function from congestion to delay. The local_disturbance variable is unused.

The above mentioned State of the station (thread) needs to be set by the station(thread) creator. We must have one module representing all the code required for properly representing one station. This module gets reused a lot by a much higher-level module to create a station graph. The process must be able to receive state from the creating thread through GenServer. It is appropriate to create one GenServer for one station graph.

Appropriate data structures must be chosen for storing state inside a station. Of all the local variables, schedule is the one that is likely to be most used. Schedule is most likely to contribute to 95% of all accesses to state variables. Of all the accesses to schedule data structure, 90% of the uses are for lookups and 10% are for updates of schedules. Also the schedules data structure must naturally represent the periodicity of a schedule at a station.

##### Updates for v1.0-alpha:
 
* To decouple the station for its various dependencies all dependency modules have to be explicitly passed to the Station at the time of initialization. This helps in giving a more logical and independent view of the station functionality while facilitating a more streamlined testing paradigm.

* Addition of qid: ```qid``` or query_id is an element that has been added to the query map as:
```elixir
query = [%{qid: "0300", src_station: 0, dst_station: 3, day: 0, arrival_time: 0}]
```
The qid would be used to help identify a query uniquely.

The tests for the Station module have been documented in [Station Tests For TS-v1.0-alpha](https://github.com/prasadtalasila/TransportScheduler/wiki/Station-Tests-for-TS-v1.0-alpha).

### Input Parser

Next step is to parse the input text files. The files of interest are:

* Stations.txt - contains entries of the form "station_number station_name_string". See ref for sample format.
* Schedule.txt - has entries of the form (vehicleID, src_station, dst_station, dept_time, arrival_time, mode_of_transport). See ref for sample format.
* Local_variables.txt - has entries of the form (station, local_var1, val1, local_var2, val2, local_var3, val3). At present, the three local variables are always: delay, congestion and local_disturbance.

The input parser has to read these files into the RAM and keep the data in a proper form ready to hand over to the respective threads.

### Registry

The TS.Registry module is the adaptation of the NetworkConstructor in this architecture. 

As in the previous architecture, we use a station network constructor (NC) to construct and populate (with state) each station. The input parser needs to be used to construct proper state data structure. The station network constructor (NC) keeps track of the mapping between a station number and its' corresponding process id. The schedule information read by input parser contains station numbers. The station numbers need to be updated with the corresponding process ids. After schedule is updated, each station process needs to get correct state from station constructor process via the GenServer.

##### Updates for TS-v1.0-alpha:

* The NetworkConstructor basically acts as the interface between the ets tables of the applications ( station code -> pid table, active query table, QC pid table), hence all interaction with these tables by other modules occur through the functions defined by the Registry behavior which the NetworkConstructor Implements.

### UC and UQC

The Update Controller (UC) and the User Query Controller (UQC) would be the APIs for the TransportScheduler app, which would handle the queries by the users. Any queries pertaining to the state of the stations would be handled by the UC, while any queries pertaining to the way the schedules would be executed and using the Dijkstra algorithm would be handled by the UQC.

### The Complete Application

Transport network along with station network constructor (NC) is in a module. The NC process is responsible for receiving external inputs and passing along the necessary messages/queries/state to station processes. Two external processes exist to provide an application program interface (API). User query controller (UQC) is the process that implements API for user queries. It receives user queries in the form of API calls and passes formatted queries to NC. NC in turn uses the transport network to find a set of travel itineraries. The identified travel itineraries are forwarded to UQC to be ultimately handed over to the user as a result of API call.

The sequence of calls for a typical user query are numbered on the given diagram. A brief explanation of this sequence is given below.

User web application makes a UQC API call giving a request for itinerary search query.

1. The formatted query is forwarded to NC.
2. NC identifies the corresponding process for the source station (labeled as S in the figure) and hands over the query.
3. Steps 4a-4h follow the time-domain Dijkstra to find a set of all possible itineraries. The set of possible itineraries are collected at destination.
4. Destination forwards the itineraries to NC.
5. NC forwards the results to UQC
5. UQC forwards the results to user.
6. The UC is responsible for updating the state of stations. UC forwards the updates to NC which hands over the updates to the respective station processes.
