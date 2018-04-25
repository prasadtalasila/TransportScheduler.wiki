Possible Performance Optimisations:

* Split the transportscheduler application into smaller parts and package them together as one OTP compliant application. The sensible parts are: Input Parser, Network (containing network controller, stations and query collector), API Services (UC, UQC).

* Separate schedule for each neighbour of a station. Utilize async wait at UQC for all the query collectors spawned. Use Elixir task for creating a query collector.

* In the present model all stations are treated equally, but it is possible when the application is deployed on actual Transport Networks certain stations will come under significantly more load (for example stations in metro cities or areas with high population density). This can be possibly fixed by having such station have multiple worker processes to distribute the load.

* the Data Structures used for the itinerary and the Station state can be abstracted into structs and also possibly optimised according to how often they're updated. Since elixir variables are immutable having a large all in one struct container may be inefficient as if the container (station state or itinerary) is updated frequently repeatedly multiple copies of the struct will have to be made. Presently the impact of this is not known and tests have to be done to get an idea.  

* In the benchmarks message passing was identified as a possible bottleneck as the size of the message being passed had a significant effect on the GenServer throughput. If in the application integration tests this is identified as a major bottleneck the list of connection structs being passed in the itinerary can be reduced to a list of tuples ```[{vehicle_ID, arrival_time, source_station}, ...]``` as compared to a struct ```[%Util.Connection{ vehicleID: "99", src_station: 1, mode_of_transport: "train", dst_station: 11, dept_time: 10_000, arrival_time: 20_000}, ...]```.