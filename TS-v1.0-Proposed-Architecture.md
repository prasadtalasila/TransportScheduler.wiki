The architecture for TS-v1.0-alpha is a refactored version of the architecture of the [previous version](https://github.com/prasadtalasila/TransportScheduler/wiki/System-Architecture).

## Overview
The application aims to implement an Itinerary planning application that can handle queries/requests in a concurrent, scalable and fault tolerant manner. It does so using the Actor model for concurrency with various Actors in the application as represented below.  

[[/images/architectureBackup.png|alt = proposed-architecture-ts-v1.0-alpha]]

* An instance of a "Station" in the application represents a Station analogous to a Real life Station.
* The Network Constructor is responsible for constructing The Network of Stations.
* The Input Parser parses the given Station Data to a format that can be handled at a "Station".
* The Registry is an application global store for any data that is shared across the application.
* The UC (Update Controller) is responsible for updating the State of the Station when there is a change in the Schedule.
* The UQC (User Query Controller) is responsible for handling requests from the user.
* Each query is assigned a unique Query Collector instance that supervises the intialisation of the query and its completion.

## Stations:
* Station is responsible for computing the itinerary according to the constraints set by the query.
* The Station may receive a just initialised query, a partially computed itinerary or Completely computed (terminal) itinerary
* The Station forwards the query to a neighbouring station that has a valid connection after updating the query itinerary.
* Station receives partially computed itinerary and sends it to each of its neighbours with a valid connection updating the itinerary with the connection with the least cost.
* If a station receives a terminal query (the station is the destination of the query) it is forwarded to the Query Collector.
* The Station also queries the Registry to keep track of the status of its neighbouring Stations and the status of the query being processed.
* Station is also responsible for keeping its own state and responding to messages that manage the state.
 
## Input Parser
* The Input Parser reads the Station Data (Station name, id, schedule, condition) stored on the Disk and uses it to construct a proper state data structure usable by the Station.

## Registry 
* The Registry maintains a mapping of the station id to its instance.
* It also maintains a table of all active queries and their respective Query Collectors.

## Network Constructor
* The Network Constructor is responsible for ensuring that each Station in the application is running.
* It gives us a supervision tree structure to the management of different Station instances.
* As in the previous architecture, we use the Network Constructor (NC) to construct and populate (with state) each station. This is done by querying the Input parser for the Station Data.
* It also fills the application global Tables in the Registry with the required Station Data.

## UQC
* The User Query Controller (UQC) provides the API for communincating with the application.
* It is not responsible for handling any query rather offloads query management by creating query specific Query Collector instances.
* Multiple instances of UQC can be running in the distributed application.

## UC
* The Update Controller (UC) provides the API for any updates or modifications to the Station State (for Example change in the Schedule).
* It will also handle the additions to the Station Network (Creation of a new Station) via NC  (Will UC have this functionality?).
* It also handles any requests regarding the State of the Stations in the Station Network (would we allow the end user to request the schedule of any station?).
* The UC is not available to query for the end user.

---

## Query Collector
* For each query there will be a corresponding Query collector instance.
* The Query Collector handles the initialisation of the Query (sending it to the source Station).
* It collects all completed itinerary until certain conditions are fulfilled (say until a certain number of completed itineraries are received).
* It also updates the status of the Query in Registry.
* The list of itineraries after further processing are sent to the UQC (or to the user?).

---

## The Complete Application

The interactions of all modules are briefly described in the following diagram:

[[/images/architectureBackup.png|alt = proposed-architecture-ts-v1.0-alpha]]

* The application starts with the Network Constructor (NC) spawning all the stations and storing their codes and pids in the Active stations table in the Registry.
* The user sends a query to the UQC starting the query pipeline in the application.
* If the query requests information or changes regarding a station process, it is handled by the UC. These can include:
1. Schedule: Getting a station's schedule, adding to a station's schedule, updating a station's schedule.
2. Create: Adding a new Station to the the Station Network (Will UC have this functionality?).
* If the query requests for an itinerary then it is handled as follows
1. A QC instance is spawned for the query.
2. The QC will add the query to the Registry.
3. The QC then queries the Registry for the instance of the Source Station and forwards the query to the Source Station.
3. The query is forwarded to other stations as identified by the Time-Domain Dijkstra algorithm, and each station updates the itinerary as it is passed along the way with the selected least cost connection.
4. The QC collects all completed itineraries (or until a certain requirement by the query is fulfilled).
5. The query is then declared stale by updating the Registry entry of the query (the query will be removed from the table).
6. The final itinerary list is then forwarded to the UQC (or back to the User directly without having the UQC in the way?).
7. The UQC then forwards the final result to the user.
