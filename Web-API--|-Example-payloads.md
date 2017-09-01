# The following are examples of datatypes used by the Web API

## Farm
```javascript
{
	"FarmId": 1,
	"Name": "Green Farms",
	"Description": "Boom",
	"Latitude": 46.9502622421856,
	"Longitude": -118.10302734375,
	"Quantity": 2,
	"Unit": "ha",
	"UserProfileId": --,
	"UserProfile": {
		"UserId": --,
		"Username": "--",
		"Email": "--",
		"Firstname": "--",
		"Lastname": "--",
		"PreferredUnits": "Metric"
	},
	"Scenarios": null
}
```

# Scenario

```javascript
{
	"ScenarioId": --,
	"Name": "Typical",
	"Description": "Just another typical day",
	"FarmId": --,
	"Farm": null,
	"StepsCompleted": 5,
	"IsLocked": false,
	"DateCreated": "2015-02-13T12:53:55.493",
	"ScenarioRun": null,
	"FarmFootprintIpcc": null,
	"Footprint": 2613.210897497609,
	"FootprintUnitAbriv": "kgCO2e",
	"FootprintLandUnits": 2342.3913498882262,
	"FootprintConsumables": 67.24419188440001,
	"FootprintInfrastructures": 192.85055791945621,
	"FootprintEquipments": 10.724797805526535,
	"LandUnits": null,
	"Consumables": null,
	"Infrastructures": null,
	"Equipments": null
}
```