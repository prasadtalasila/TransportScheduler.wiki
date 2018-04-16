## Registry

The Registry module provides an interface to query the Process Registry for Station and Query Collector Processes implemented via the erlang pg2 module.  

The interface allows:
* Lookup of Station PID via station code.
* Registering a Station process (as a key value pair consisting of station code and station PID).
* Lookup of Query Collector PID via the Query ID associated with the Query Collector.
* Registering a Query Collector process (using the query ID and the Query Collector PID).
* Checking if a Query is stale or active (check if the Query is still Registered via Registry).

## pg2  
pg2 implements process groups allowing one to send a message to one or all group members. The groups database is visible as well as distributed across all connected erlang nodes hence giving a distributed Process Registry.  
The following functions of pg2 were used in the Registry implementation.  
  
  
#### 1. ```create/1```  
* It is used to create an empty process group named using either the station code or query ID.  
```elixir
:pg2.create(group)
```
#### 2. ```join/2```  
* It is used to add a process to a process group.  
```elixir
:pg2.join(group, pid)
```
### 3. ```get_members/1```  
* It is used to get the list of all processes in a process group (named using station code or query ID).  
```elixir
# Get list of process registered under 'group'.
:pg2.get_members(group)
```
#### 4. ```leave/2```  
* It is used to remove a process from a process group. One should note that should a process dies it will be automatically removed from any process group it is registered in.
```elixir
# Remove process with pid 'pid' from group 'group'
:pg2.leave(group, pid)
```
#### 5. ```delete/1```  
* It is used to remove/delete a given process group.
```elixir
:pg2.delete(group)
```