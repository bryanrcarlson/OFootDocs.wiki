This tutorial assumes you have a username and password and are familiar with [Postman](https://www.getpostman.com/).

## Getting a simple carbon footprint using the OFoot Web API and Postman
### Step 1: Setup Postman

1. Authorization: Use Basic Auth and enter your Username and Password in the associated fields.
2. Headers: Add the following key-value pairs: Content-Type:application/json, Authorization:Basic {encrypted password}.  Note that Postman should add Auth automatically.

### Step 2: Create a farm
1. Change the HTTP Verb to POST
2. Enter the following into the address bar: https://ofoot.wsu.edu/api/farm?preferredUnits=US
2. Edit the Body to include a JSON Farm object
```javascript
{
    "Name": "Happy Farm",
    "Description": "We're green and glad",
    "Latitude": 46.9502,
    "Longitude": -118.1030,
    "Quantity": 5,
    "Unit": "ac",
}
```
3. Note the FarmId value in the HTTP response

### Step 3: Create a scenario
1. Enter the following into the address bar: https://ofoot.wsu.edu/api/farm/{farmId}/scenario?preferredUnits=US
2. Edit Body to include JSON Scenario object
```javascript
{
    "Name": "Business as usual",
    "Description": "My base operations to be compared with"
}
```
3. Note the ScenarioId value in the HTTP response

### Step 4: Add some inventory items
1. Enter the following into the address bar: https://ofoot.wsu.edu/api/farm/{farmId}/scenario/{scenarioId}/inventoryequipment?preferredUnits=US
2. Edit Body to include JSON InventoryEquipment object.  Note that FarmEquipmentId's can be found using /farmequipment endpoint with a GET verb.  That will also list the units that the "Quantity" property applies to.
```javascript
{
    "FarmEquipmentId": 2,
    "Name": "Tiller",
    "Quantity": 127.86,
    "ManufacturedYear": 1983,
    "EndOfLifeYear": 2019
}
```
3. Add infrastructure: https://ofoot.wsu.edu/api/farm/{farmId}/scenario/{scenarioId}/inventoryinfrastructure?preferredUnits=US
```javascript
{
    "FarmInfrastructureId": 146,
    "Name": "Fencing",
    "Quantity": 500,
    "ManufacturedYear": 1990,
    "EndOfLifeYear": 2019
}
```

### Step 5: Calculate your footprint
1. Change HTTP Verb to PATCH
2. Enter the following: https://ofoot.wsu.edu/api/farm/{farmId}/scenario/{scenarioId}/calculateFootprint

### Step 6: Check on your footprint
1. Change HTTP Verb to GET
2. Enter the following: https://ofoot.wsu.edu/api/farm/{farmId}/scenario/{scenarioId}
3. You'll see your calculated footprint!

### Step 7: Moving forward
Visit the [Web API Reference](https://github.com/bryanrcarlson/OFootDocs/wiki/Web-API) to discover more endpoints and make sure to view [data structures](https://github.com/bryanrcarlson/OFootDocs/wiki/Web-API--%7C-Data-Structure).