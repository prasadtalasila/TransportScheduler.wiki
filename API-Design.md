The RESTful API has been implemented using [Maru](https://maru.readme.io/), a REST-like API framework for Elixir.

The API functionality can be divided into two portions:  
1. User Query Controller (UQC)  
2. Update Controller (UC)

For more details, refer [this](https://github.com/prasadtalasila/TransportScheduler/wiki) Wiki page.

## User Query Controller (UQC)
The UQC implements only one API call, viz:

1. Get travel itinerary from source to destination  
Request URL: {baseURL}/api/search?source=11052&destination=11562&date=04-10-2016&time=08-30  
```
curl -X GET '{baseURL}/api/search?source=11052&destination=11562&date=04-10-2016&time=08-30'
```  
Response Body:  
```json
{
	source: 11052,
	destination: 11562,
	itineraries: [
		{
			arrival_time: 45000,
			dept_time: 900,
			dst_station: 11562,
			mode_of_transport: "train",
			src_station: 11052,
			vehicleID: 11043
		}
	]
}
```
or
```json
{
	error: "Invalid data"
}
```   
Response Code:  
+ 200 (Success)
+ 400 (Invalid value or station not found)

## Update Controller

1. Get schedule of a station  
Request URL: {baseURL}/api/station/schedule?station_code=11052&date=04-10-2016  
```  
curl -X GET '{baseURL}/api/station/schedule?station_code=11052&date=04-10-2016'  
```  
Response Body:  
```json
[
	{
		arrival_time: 45000,
		dept_time: 900,
		dst_station: 11562,
		mode_of_transport: "train",
		src_station: 11052,
		vehicleID: 11043
	},
	{
		arrival_time: 63300,
		dept_time: 300,
		dst_station: 11357,
		mode_of_transport: "train",
		src_station: 11052,
		vehicleID: 19019
	}
]
```  
or
```json
{
	error: "Invalid data"
}
```  
Response Code:  
+ 200 (Success)
+ 400 (Invalid value or schedule not found)

2. Update a station's schedule: One may either add an entry to the schedule or update an existing entry in the schedule.

1. Add an entry to schedule  
Request URL: {baseURL}/api/station/schedule  
```  
curl -X POST --header 'Content-Type: application/json' --header 'Accept: application/json' -d '{"sched": {"vehicleID": 11043, "src_station": 11052, "dst_station": 11562, "dept_time": 900, "arrival_time": 45000, "mode_of_transport": "train"} }' '{baseURL}/api/station/schedule'
```
Response Body:  
```json
{
	arrival_time: 45000,
	dept_time: 900,
	dst_station: 11562,
	mode_of_transport: "train",
	src_station: 11052,
	vehicleID: 11043
}
```  
or
```json
{
	error: "Invalid data"
}
```  
Response Code:  
+ 200 (Success)
+ 400 (Invalid value)

2. Update existing schedule  
Request URL: {baseURL}/api/station/schedule  
```  
curl -X PUT --header 'Content-Type: application/json' --header 'Accept: application/json' -d '{"sched": {"vehicleID": 11043, "src_station": 11052, "dst_station": 11562, "dept_time": 900, "arrival_time": 45000, "mode_of_transport": "train"} }' '{baseURL}/api/station/schedule'
```
Response Body:  
```json
{
	arrival_time: 45000,
	dept_time: 900,
	dst_station: 11562,
	mode_of_transport: "train",
	src_station: 11052,
	vehicleID: 11043
}
```  
or
```json
{
	error: "Invalid data"
}
```  
Response Code:  
+ 200 (Success)
+ 400 (Invalid value)
+ 404 (Entry not found)
+ 405 (Validation exception)

3. Get state of a station  
Request URL: {baseURL}/api/station/schedule?source=11052  
```  
curl -X GET '{baseURL}/api/station/schedule?source=11052'  
```  
Response Body:  
```json
{
	congestion: none,
	delay: 1.34,
	disturbance: yes
}
```  
or
```json
{
	error: "Invalid data"
}
```  
Response Code:  
+ 200 (Success)  
+ 400 (Invalid value or station not found)

4. Update state of a station  
Request URL: {baseURL}/api/station/state  
```  
curl -X PUT --header 'Content-Type: application/json' --header 'Accept: application/json' -d '{"source": 11052, "congestion": "low", "delay": 1.34, "disturbance": "yes" }' '{baseURL}/api/station/state'
```
Response Body:  
```json
{
	source: 11052,
	congestion: "low",
	delay: 1.34,
	disturbance: "yes"
}
```  
or
```json
{
	error: "Invalid data"
}
```  
Response Code:  
+ 200 (Success)
+ 400 (Invalid value)
+ 404 (Entry not found)
+ 405 (Validation exception)

5. Create a new station  
Request URL: {baseURL}/api/station/create  
```  
curl -X POST --header 'Content-Type: application/json' --header 'Accept: application/json' -d '{"station": {"locVars": {"congestion": "high", "delay": 0.78, "disturbance": "no"}, "schedule": {"vehicleID": 11043, "src_station": 11052, "dst_station": 11562, "dept_time": 900, "arrival_time": 45000, "mode_of_transport": "train"}, "station_number": 11052, "station_name": "Bangalore City" } }' '{baseURL}/api/station/create'
```
Response Body:  
```json
{
	station: 
	{
		locVars:
		{
			congestion: "high",
			delay: 0.78,
			disturbance: "no"
		},
		schedule:
		{
			arrival_time: 45000,
			dept_time: 900,
			dst_station: 11562,
			mode_of_transport: "train",
			src_station: 11052,
			vehicleID: 11043
		},
		station_number: 11052,
		station_name: "Bangalore City"
	}
}
```  
or
```json
{
	error: "Invalid data"
}
```  
Response Code:  
+ 200 (Success)
+ 400 (Invalid value)

## Resources
The following resources were referred to during the API design:  
+ [Atlassian Developers](https://docs.atlassian.com/confluence/REST/latest/)  
+ [JSON](http://www.json.org/)  
+ [Bocoup](https://bocoup.com/weblog/documenting-your-api)  
+ [Swagger](http://petstore.swagger.io/#/pet)  
