Possible Performance Optimisations:

* Split the transportscheduler application into smaller parts and package them together as one OTP compliant application. The sensible parts are: Input Parser, Network (containing network controller, stations and query collector), API Services (UC, UQC).

* Separate schedule for each neighbour of a station. Utilize async wait at UQC for all the query collectors spawned. Use Elixir task for creating a query collector.

* In the present model all stations are treated equally, but it is possible when the application is deployed on actual Transport Networks certain stations will come under significantly more load (for example stations in metro cities or areas with high population density). This can be possibly fixed by having such station have multiple worker processes to distribute the load.

* the Data Structures used for the itinerary and the Station state can be abstracted into structs and also possibly optimised according to how often they're updated. Since elixir variables are immutable having a large all in one struct container may be inefficient as if the container (station state or itinerary) is updated frequently repeatedly multiple copies of the struct will have to be made. Presently the impact of this is not known and tests have to be done to get an idea.  