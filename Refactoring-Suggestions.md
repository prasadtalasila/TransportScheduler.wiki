* Use gen_server + fsm for representing a transport station
* Use Elixir task for creating a query collector
* Utilize async wait at UQC for all the query collectors spawned.

Possible Performance Optimisations:

* In the present model all stations are treated equally, but it is possible when the application is deployed on actual Transport Networks certain stations will come under significantly more load (for example stations in metro cities or areas with high population density). This can be possibly fixed by having such station have multiple worker processes to distribute the load.

* the Data Structures used for the itinerary and the Station state can be abstracted into structs and also possibly optimised according to how often they're updated. Since elixir variables are immutable having a large all in one struct container may be inefficient as if the container (station state or itinerary) is updated frequently repeatedly multiple copies of the struct will have to be made. Presently the impact of this is not known and tests have to be done to get an idea.  

* In the present fsm model if an itinerary with self loop is constructed it is forwarded to the neighbouring station and the test for a self loop is only done when the itinerary is received by the neighbouring station. It will only be a minor change to add the check for self loops before a query is forwarded.