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

[[images/station_fsm.png]]