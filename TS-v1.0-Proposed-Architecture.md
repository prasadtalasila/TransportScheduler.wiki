The architecture for TS-v1.0-alpha is a refactored version of the architecture of the [previous version](https://github.com/prasadtalasila/TransportScheduler/wiki/System-Architecture).

## Overview
The application aims to implement an Itinerary planning application that can handle queries/requests in a concurrent, scalable and fault tolerant manner. It does so using the Actor model for concurrency with various Actors in the application as represented below.  

[[/images/architecture.png|alt = proposed-architecture-ts-v1.0-alpha]]

* An instance of a "Station" in the application represents a Station analogous to a Real life Station.
* The Network Constructor is responsible for constructing The Network of Stations.
* The Input Parser parses the given Station Data to a format that can be handled at a "Station".
* The Registry is an application global store for any data that is shared across the application.
* The UC (Update Controller) is responsible for updating the State of the Station when there is a change in the Schedule.
* The UQC (User Query Controller) is responsible for handling requests from the user.
* Each query is assigned a unique Query Collector instance that supervises the intialisation of the query and its completion.

## Stations:
1. Station is responsible for computing the itinerary according to the constraints set by the query.
2. The Station may receive a just initialised query, a partially computed itinerary or Completely computed (terminal) itinerary
3. The Station forwards the query to a neighbouring station that has a valid connection after updating the query itinerary.
4. Station receives partially computed itinerary and sends it to each of its neighbours with a valid connection updating the itinerary with the connection with the least cost.
5. If a station receives a terminal query (the station is the destination of the query) it is forwarded to the Query Collector.
1. Station is also responsible for keeping its own state and responding to messages that manage the state.


## Input Parser

Next step is to parse the input text files. The files of interest are:

* Stations.txt - contains entries of the form "station_number station_name_string". See ref for sample format.
* Schedule.txt - has entries of the form (vehicleID, src_station, dst_station, dept_time, arrival_time, mode_of_transport). See ref for sample format.
* Local_variables.txt - has entries of the form (station, local_var1, val1, local_var2, val2, local_var3, val3). At present, the three local variables are always: delay, congestion and local_disturbance.

The input parser has to read these files into the application and keep the data in a proper form ready to hand over to the respective modules.

The input parser needs to be used to construct proper state data structure. The schedule information read by input parser contains station numbers. The station numbers need to be updated with the corresponding process ids.


## Registry 
The Registry module is a behavior that the Network Constructor adopts. The registry keeps track of the mapping between a station number and its' corresponding process id. 

The Registry behavior is adopted by maintaining ets tables that keep track of the queries and the spawned station processes. These include:

* Active stations table (station_code -> pid): It maps each station_code with the corresponding pid of the station, with the key as station_code.


## Network Constructor

As in the previous architecture, we use the Network Constructor (NC) to construct and populate (with state) each station. The input parser gives the station state to network constructor.  After schedule is updated, each station process needs to get correct state from station constructor process via the GenServer.

The Registry behavior is adopted by maintaining ets tables that keep track of the queries and the spawned station processes. These include:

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