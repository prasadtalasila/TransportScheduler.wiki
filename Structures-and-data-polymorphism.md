The TransportScheduler application uses several Elixir structures to represent the data.

## In station.ex ##
Each station is a GenStateMachine process. The FSM maintains the station in "nodata" state until station is updated with data in the form of an Elixir struct called StationStruct. The updated values within StationStruct determine whether the station will be in "automated" state or "shutdown" state.

## StationStruct ##
The structure has default values as follows:
```   
%StationStruct{  
  locVars: %{delay: nil, congestionDelay: nil, congestion: nil, disturbance: nil},  
  schedule: [%{vehicleID: nil, src_station: nil, dst_station: nil, dept_time: nil, arrival_time: nil, mode_of_transport: nil}],  
  station_number: nil, station_name: nil, pid: nil, congestion_low: 2, congestion_high: 3, choose_fn: 1  
}
```

### locVars ###
Within StationStruct is an Elixir map called locVars. This maps values to variables pertaining to local factors of a particular station.

### schedule ###
Within StationStruct is an Elixir list called schedule. This is a list of data of Elixir map type. Each element of the list contains a map which maps values to variables pertaining to transport vehicles between stations.

For example, possible values for StationStruct type data could be:  
``` 
%StationStruct{  
  choose_fn: 1, congestion_high: 3, congestion_low: 2, pid: nil, station_name: nil, station_number: nil,  
  locVars: %{congestion: "low", congestionDelay: 0.44, delay: 0.22, disturbance: "no"},  
  schedule: [%{arrival_time: 45000, dept_time: 900, dst_station: 2, mode_of_transport: "train", src_station: 5, vehicleID: 11043}, %{arrival_time: 63300, dept_time: 300, dst_station: 7, mode_of_transport: "train", src_station: 5, vehicleID: 19019}]  
}
```

## In station_functions.ex ##
There is a function that takes choose_fn value as parameter to decide which function is to be called to update the station local variable values.

This function selects the respective function using a map that maps choose_fn values to the appropriate function call.  
For instance:   
```
%{   
  1 => fn (delay, factor) -> compute_congestion_delay1(delay, factor) end,   
  2 => fn (delay, factor) -> compute_congestion_delay2(delay, factor) end,   
  3 => fn (delay, factor) -> compute_congestion_delay3(delay, factor) end   
}   
```

## In station_constructor.ex ##
StationConstructor holds a registry of all station processes. This is done using a map that maps station name to an Elixir tuple of {code, pid} where station code and process pid are stored.


## In station.ex ##
To handle changes in input data structures, Station module implements data polymorphism. The pattern matching functionality of Elixir is exploited. The parameter passed to a function that takes StationStruct type is checked against various possible such structures. Hence the functions are overloaded and appropriate one is selected given a particular input structure.
For instance, the update(station, newVars) function takes some %StationStruct{}. If a new %StationStructNew{} was introduced, the function would be overloaded as shown. The newly added callback updatenew must handle this new datatype. If some %StationStructNewest{} has a structure build with additional information on top of the existing %StationStruct{}, it can use the same callback which only limits access to the permitted elements of the new structure.
```
def update(station,  %StationStruct{} = newVars) do
  GenStateMachine.cast(station, {:update, newVars})
end

def update(station,  %StationStructNew{} = newVars) do
  GenStateMachine.cast(station, {:updatenew, newVars})
end
```