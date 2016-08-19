Welcome to the TransportScheduler wiki!

This repository consists of code for running an integral part of the Transport Scheduler application - the various stations in the country. The entire transport skeleton of the country (here India) can be modelled as a network of different nodes, where each node is one station and the various nodes are interlinked if a mode of transport exists among them. Hence, the entire transport network can visualised as a visibly large yet finite graph.

Our objective is to implement each node/vertex of this graph as a single thread/process that runs independently in the absence of a query. Every run of the process updates the values of local variables at each station (congestion, delay and disturbances), which it obtains from a data server. Such an implementation must run perfectly for several thousands of stations.

###Stations###
Each station is to be allocated a dedicated thread on BeamVM. Each station implements the state machine whose primary inputs are the following.

1. user queries to be given by User Query Controller (UQC) thread.
2. Virtual vehicle arrivals at specified time periods
3. Schedule of transport vehicles departing from the station in the format of (vehicleID, src_station, dst_station, dept_time, arrival_time, mode_of_transport)--hint, for our case, src_station will be same with in a process representing a station, hence, can be ignored.