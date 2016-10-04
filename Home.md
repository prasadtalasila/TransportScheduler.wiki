Welcome to the TransportScheduler wiki!

This repository consists of code for running an integral part of the Transport Scheduler application - the various stations in the country. The entire transport skeleton of the country (here, India) can be modeled as a network of different nodes, where each node is one station and the various nodes are interlinked if a mode of transport exists among them. Hence, the entire transport network can visualized as a visibly large yet finite graph.

Our objective is to implement each node/vertex of this graph as a single process that runs independently in the absence of a query. Every run of the process updates the values of local variables at each station (congestion, delay and disturbances), which it obtains from a data server. Such an implementation must run perfectly for several thousands of stations.

###Stations###
Each station is to be allocated a dedicated thread on BeamVM. Each station implements the state machine whose primary inputs are the following.

1. User queries to be given by User Query Controller (UQC) thread.
2. Virtual vehicle arrivals at scheduled time periods

The state of the state machine would be represented by the following structures.

1. **Schedule of transport vehicles** departing from the station in the format of (vehicleID, src_station, dst_station, dept_time, arrival_time, mode_of_transport). For our case, src_station will be same with in a process representing a station, hence, can be ignored. All the variables are int type except for vehicleID and mode_of_transport. vehicleID and mode_of_transport are of string type.
2. **Local variables** representing a data structure of all possible variables with their corresponding values. For example, we can have a structure with three variables delay, congestion and local_disturbance.
<pre>
   struct {
        int delay;
        String congestion; //values - none, low, medium, high
        String local_disturbance; //values - none, strike, shutdown
   }
</pre>
  This structure can have more local variables in future. At present, we read the local variables from csv file in the format: (station, local_var1, val1, local_var2, val2,...). The number of local variables can change from one line to next. But, we can start with an assumption of exactly three local variables per line.
3. **Mapping functions**. These mapping functions translate one local variable to another one. For now, we have a mapping function from congestion to delay. The local_disturbance variable is unused.

The above mentioned **State** of the station (thread) needs to be set by the station(thread) creator. We must have one module representing all the code required for properly representing one station. This module gets reused a lot by a much higher-level module to create a station graph. The process must be able to receive state from the creating thread through GenServer. It is appropriate to create one GenServer for one station graph.

Appropriate data structures must be chosen for storing state inside a station. Of all the local variables, _schedule_ is the one that is likely to be most used. Schedule is most likely to contribute to 95% of all accesses to state variables. Of all the accesses to schedule data structure, 90% of the uses are for lookups and 10% are for updates of schedules. Also the schedules data structure must naturally represent the periodicity of a schedule at a station.
 
_Proper tests for a station module are:_

1. Test the creation of a station thread with the empty tables of correct format -- schedule, local variables and mapping functions. (completed)
2. Station process constructor reads the state correctly from source text files. (completed)
3. Station constructor passes the state from the station/process constructor to the station itself. Use the received state information to populate the three tables. (completed)
4. Check the effect of mapping functions on local variables by looking at the influence of congestion on delay. (completed)
5. Station process accepts incoming user query with partial itinerary. Each user query shall be of the form:    
   Query: S->D@t1    
   Itinerary: S->A@t2; A->B@t6; ...   
   At source station, the itinerary would be empty, but with search process, the itinerary gets built towards the destination. In this test, we only check for the acceptance of the query by the station from GenServer.
6. Station process can take a query and emit a new query.
7. Station process discards infeasible queries.
8. Station process can update a query with time-domain Dijkstra algorithm and send out new query.

###Input Parser###
Next step is to parse the input text files. The files of interest are:

1. Stations.txt - contains entries of the form "station_number station_name_string". See [ref](https://github.com/prasadtalasila/MMTP/blob/master/CSA_DCT/Stations.txt) for sample format.
2. Schedule.txt - has entries of the form (vehicleID, src_station, dst_station, dept_time, arrival_time, mode_of_transport). See [ref](https://github.com/prasadtalasila/MMTP/blob/master/CSA_DCT/DCTable.txt) for sample format.
3. Local_variables.txt - has entries of the form (station, local_var1, val1, local_var2, val2,local_var3, val3). At present, the three local variables are always: delay, congestion and local_disturbance.

The input parser has to read these files into the RAM and keep the data in a proper form ready to hand over to the respective threads.

_Proper tests for input parser module are:_

1. Reading of all the files. (completed)
2. Construction of proper data structures to pass the state information to station processes. (completed)

###Station Graph###
Next step is to fashion a station graph out of the station and input parser modules created before. Here, we use a station network constructor (NC) to construct and populate (with state) each station. The input parser needs to be used to construct proper state data structure. The station network constructor (NC) keeps track of the mapping between a station number and its' corresponding process id. The schedule information read by input parser contains station numbers. The station numbers need to be updated with the corresponding process ids. After schedule is updated, each station process needs to get correct state from station constructor process via the GenServer.

_Proper tests for a station graph module are:_

1. Construction of two station processes. (completed)
2. Creation a lookup index of station numbers and their corresponding process ids. (completed)
3. Read and update the transport schedule for process ids. (completed)
4. Send state to two station processes. (completed)
5. Repeat the tests #1-4 for more than two stations. (completed)
6. Construct a transport graph of two stations and make one station pass a single query to a neighbouring station.
7. Construct a transport graph of two stations and make one station pass a compound query to a neighbouring station.
8. Repeat the tests #6-7 for more than two stations.
9. Construct a transport graph of two stations and make them create perform time-domain Dijkstra to generate one travel itinerary..
10. Repeat test #9 for transport graph of four stations having complete connectivity (a K4 complete graph).
11. Repeat test #9 for an arbitrary transport graph of 10 stations.


###Complete Application###
The complete application would have transport station graph/network and a related processes as shown below.
[[images/network-module-with-api.png]]

Transport network along with station network constructor (NC) is in a module. The NC process is responsible for receiving external inputs and passing along the necessary messages/queries/state to station processes. Two external processes exist to provide an application program interface (API). User query controller (UQC) is the process that implements API for user queries. It receives user queries in the form of API calls and passes formatted queries to NC. NC in turn uses the transport network to find a set of travel itineraries. The identified travel itineraries are forwarded to UQC to be ultimately handed over to the user as a result of API call.

The sequence of calls for a typical user query are numbered on the given diagram. A brief explanation of this sequence is given below.

1. User web application makes a UQC API call giving a request for itinerary search query.
2. The formatted query is forwarded to NC.
3. NC identifies the corresponding process for the source station (labeled as S in the figure) and hands over the query.
4. Steps 4a-4h follow the time-domain Dijkstra to find a set of all possible itineraries. The set of possible itineraries are collected at destination.
5. Destination forwards the itineraries to NC.
6. NC forwards the results to UQC
7. UQC forwards the results to user.

There is a state Update Controller (UC) which is responsible for updating the state of stations. UC forwards the updates to NC which hands over the updates to the respective station processes.


_Proper tests for a complete application are:_

1. Construction of transport network graph for four stations; all processes of transport network module including SPC are initialized correctly.
2. UQC can send a query to transport network module (actually to NC).
3. UQC receives set of feasible itineraries from transport network module (actually from NC).
4. API call happens from user end and results get forwarded to user.
