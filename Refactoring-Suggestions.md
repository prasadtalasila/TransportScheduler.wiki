* Use gen_server + fsm for representing a transport station
* use workex for queue management at stations and query collectors
* Use Elixir task for creating a query collector
* Utilize async wait at UQC for all the query collectors spawned.