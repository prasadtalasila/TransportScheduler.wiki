### Proposed Architecture for TS-v1.0-alpha:  

The architecture for TS-v1.0-alpha is a refactored version of the architecture of the previous version. There are a few changes in the modules and their interactions with each other. The architecture is described in detail below:

#### Stations:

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
 
To decouple the station for its various dependencies all dependency modules have to be explicitly passed to the Station at the time of initialization. This helps in giving a more logical and independent view of the station functionality while facilitating a more streamlined testing paradigm.

The tests for the Station module have been documented in [Station Tests For TS-v1.0-alpha](https://github.com/prasadtalasila/TransportScheduler/wiki/Station-Tests-for-TS-v1.0-alpha).

The changes in the new re factored and modified architecture are as follows:

* The NetworkConstructor basically acts as the interface between the ets tables of the applications ( station code -> pid table, active query table, QC pid table), hence all interaction with these tables by other modules occur through the functions defined by the Registry behavior which the NetworkConstructor Implements.
