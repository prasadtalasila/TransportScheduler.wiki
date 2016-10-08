The TransportScheduler application uses several Elixir structures to represent the data.

#Stations
Each station is a GenStateMachine process. The FSM maintains the station in "nodata" state until station is updated with data in the form of an Elixir struct called StationStruct. The updated values within StationStruct determine whether the station will be in "automated" state or "shutdown" state.

##StationStruct
%StationStruct{locVars: %{delay: nil, congestionDelay: nil, congestion: nil, disturbance: nil}, schedule: [%{vehicleID: nil, src_station: nil, dst_station: nil, dept_time: nil, arrival_time: nil, mode_of_transport: nil}], station_number: nil, station_name: nil, pid: nil, congestion_low: 2, congestion_high: 3, choose_fn: 1}

For example, possible values for StationStruct type data could be
%StationStruct{choose_fn: 1, congestion_high: 3, congestion_low: 2, pid: nil, station_name: nil, station_number: nil, locVars: %{congestion: "low", congestionDelay: 0.44, delay: 0.22, disturbance: "no"}, schedule: [%{arrival_time: 45000, dept_time: 900, dst_station: 2, mode_of_transport: "train", src_station: 5, vehicleID: 11043}, %{arrival_time: 63300, dept_time: 300, dst_station: 7, mode_of_transport: "train", src_station: 5, vehicleID: 19019}]}

###locVars
Within StationStruct is an Elixir map called locVars. This maps values to variables pertaining to local factors of a particular station.

###schedule
Within StationStruct is an Elixir list called schedule. This is a list of data of Elixir map type. Each element of the list contains a map which maps values to variables pertaining to transport vehicles between stations.
