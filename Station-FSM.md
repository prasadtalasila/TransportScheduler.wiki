The Station module in TS-v1.0 is modeled as a Finite State Machine, with predefined states and transitions. The following code outline aims at laying out the FSM functionality of the Station module.

```python
switch (state):
	start:
		data_input:
			update_state();
			state = ready;
		break;

	ready:
		update:
			# Update the variables of station
			update_state();
			state = ready;
		query_input:
			state = query_rcvd;
		break;

	query_rcvd:
		status = query_status();
		switch (status):
			invalid:
				state = ready;
				break;
			collect:
				# Send query to qc
				send_to_qc();
				state = ready;
				break;
			valid:
				state = query_init;
				break;
		break;

	query_init:
		# Initialise neighbour_fulfilled boolean array
		neighbours = init_neighbours();
		# Initialise pointers to list heads of other_means and schedule
		om = other_means.head;
		sched = schedule.head;
		state = neighbour_fulfilment_check;
		break;

	query_fulfilment_check:
		# Check if all the neighbours have been visited once
		if (stop_fn()):
			state = ready;
		else:
			state = compute_itinerary;
		break;

	compute_itinerary:
		for all c in other_means:
			# If connection is feasible and preferences followed 
			if (feasibility_check(c) and pref_check(c)):
				# Update query by adding the connection at the end
				update_query(c, query);
				# Send to the dst_station of the conn
				send_to_neighbour(dst(c), c);
				# Update neighbour_fulfilment array
				neighbours.update();
				state = query_fulfilment_check;
				break;

		for all c in schedule:
			# If connection is feasible and preferences followed 
			if (feasibility_check(c) and pref_check(c)):
				# Update query by adding the connection at the end
				update_query(c, query);
				# Send to the dst_station of the conn
				send_to_neighbour(dst(c), c);
				# Update neighbour_fulfilment array
				neighbours.update();
				state = query_fulfilment_check;
				break;
```
We can visualize the FSM as follows:

[[/images/state_diagram.png|alt = Station State Diagram]]

<details><summary>PlantUML code for Station State Diagram</summary>
<pre>
@startuml
[*] -> start
start -down-> ready : input_data(station_vars, registry, qc)
ready -left-> ready : update(new_vars)
ready -down-> query_rcvd : query_input(itinerary)
query_rcvd -> ready : check_query_status && query_status(station_vars, registry, itinerary) == :invalid | :collect
query_rcvd -down-> query_init : check_query_status && query_status(station_vars, registry, itinerary) == :valid
query_init -down-> query_fulfilment_check : intialize
query_fulfilment_check -down-> compute_itinerary : check_stop && stop_fn() == true
query_fulfilment_check -down-> ready : check_stop && stop_fn() == false
compute_itinerary -> query_fulfilment_check : check_stop
@enduml
</pre>
</details>

The [station FSM](https://github.com/prasadtalasila/TransportScheduler/wiki/Station-FSM) page contains more information about the state machine used in station process.