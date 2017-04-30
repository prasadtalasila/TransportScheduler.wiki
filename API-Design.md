The RESTful API has been implemented using [Maru](https://maru.readme.io/), a REST-like API framework for Elixir.

The API functionality can be divided into two portions:  
1. User Query Controller (UQC)  
2. Update Controller (UC)

For more details, refer [this](https://github.com/prasadtalasila/TransportScheduler/wiki) Wiki page.

## User Query Controller (UQC)
The UQC implements only one API call, viz:

1. Get travel itinerary from source to destination  
Request URL: {baseURL}/api/search?source=11&destination=1162&date=04-10-2016&start_time=40000&end_time=172800
```bash
curl -X GET '{baseURL}/api/search?source=11&destination=1162&date=04-10-2016&start_time=40000&end_time=172800'
```  
Response Body:  
```json
[
	{
		arrival_time: 45000,
		dept_time: 900,
		dst_station: 1162,
		mode_of_transport: "train",
		src_station: 11,
		vehicleID: "11043"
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
+ 200 (OK)
+ 400 (Invalid value or station not found)

## Update Controller

1. Get schedule of a station  
Request URL: {baseURL}/api/station/schedule?station_code=112&date=04-10-2016  
```bash  
curl -X GET '{baseURL}/api/station/schedule?station_code=112&date=04-10-2016'  
```  
Response Body:  
```json
[
	{
		arrival_time: 45000,
		dept_time: 900,
		dst_station: 562,
		mode_of_transport: "train",
		src_station: 112,
		vehicleID: "11043"
	},
	{
		arrival_time: 63300,
		dept_time: 300,
		dst_station: 157,
		mode_of_transport: "train",
		src_station: 112,
		vehicleID: "19019"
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
Request URL: {baseURL}/api/station/schedule/add
```bash  
curl -X POST --header 'Content-Type: application/json' --header 'Accept: application/json' -d '{"entry": {"vehicleID": "11043", "src_station": 11, "dst_station": 162, "dept_time": 900, "arrival_time": 45000, "mode_of_transport": "train"} }' '{baseURL}/api/station/schedule/add'
```
Response Body:  
```
    New Schedule added!
```  
or
```json
{
	error: "Invalid data"
}
```  
Response Code:  
+ 201 (Created)
+ 400 (Invalid value)

2. Update existing schedule  
Request URL: {baseURL}/api/station/schedule/update  
```bash  
curl -X PUT --header 'Content-Type: application/json' --header 'Accept: application/json' -d '{"entry": {"vehicleID": "11043", "src_station": 52, "dst_station": 112, "dept_time": 900, "arrival_time": 45000, "mode_of_transport": "train"} }' '{baseURL}/api/station/schedule/update'
```
Response Body:  
```
    Schedule Updated!
```  
or
```json
{
	error: "Invalid data"
}
```  
Response Code:  
+ 202 (Accepted)
+ 400 (Invalid value)
+ 404 (Entry not found)
+ 405 (Validation exception)

3. Get state of a station  
Request URL: {baseURL}/api/station/state?station_code=2  
```bash  
curl -X GET '{baseURL}/api/station/state?station_code=2'  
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
Request URL: {baseURL}/api/station/state/update  
```bash  
curl -X PUT --header 'Content-Type: application/json' --header 'Accept: application/json' -d '{"station_code": 1105, "local_vars": {"congestion": "low", "delay": 1.34, "disturbance": "yes" } }' '{baseURL}/api/station/state/update'
```
Response Body:  
```
    State Updated!
```  
or
```json
{
	error: "Invalid data"
}
```  
Response Code:  
+ 202 (Accepted)
+ 400 (Invalid value)
+ 404 (Entry not found)
+ 405 (Validation exception)

5. Create a new station  
Request URL: {baseURL}/api/station/create  
```  
curl -X POST --header 'Content-Type: application/json' --header 'Accept: application/json' -d '{ {"locVars": {"congestion": "high", "delay": 0.78, "disturbance": "no"}, "schedule": {"vehicleID": "11043", "src_station": 1102, "dst_station": 62, "dept_time": 900, "arrival_time": 45000, "mode_of_transport": "train"}, "station_code": 1102, "station_name": "Bangalore City" } }' '{baseURL}/api/station/create'
```
Response Body:  
```
    New Station created!
```  
or
```json
{
	error: "Invalid data"
}
```  
Response Code:  
+ 201 (Created)
+ 400 (Invalid value)

## Resources
The following resources were referred to during the API design:  
+ [Atlassian Developers](https://docs.atlassian.com/confluence/REST/latest/)  
+ [JSON](http://www.json.org/)  
+ [Bocoup](https://bocoup.com/weblog/documenting-your-api)  
+ [Swagger](http://petstore.swagger.io/#/pet)  
