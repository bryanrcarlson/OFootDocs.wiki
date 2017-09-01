# Introduction
All data exchanged between the user, the simulation models and databases are mediated by a web API. Communication with the API occurs over standard HTTP methods and uses JSON as the message exchange format.  The web API uses basic authentication over a Secure Socket Layer (SSL), so each request requires user login information to be specified in the HTTP header.  The base Uniform Resource Locator (URL) of the web API is https://ofoot.wsu.edu/api/ and utilizes an internet media type of “application/json”.  All processes required to generate a farm’s carbon footprint can be accomplished using the web API.

# Getting started
Using the API requires a user account and a method to send and receive HTTP calls.  Create an account here: https://ofoot.wsu.edu/

Data types and structure can be found here: [Web API | Data Structure](https://github.com/bryanrcarlson/OFootDocs/wiki/Web-API--%7C-Data-Structure)
# Endpoint Reference
Base URL: https://ofoot.wsu.edu/api/

The Web API supports get all, get, update and delete in the following pattern:

| Method | Endpoint | Returns | Body |
| --- | --- | --- | --- |
| GET | /farm | Farms | NA |
| GET | /farm/{id} | Farm | NA |
| PUT | /farm/{id} | Farm | Farm |
| POST | /farm | Farm | Farm |
| DELETE | /farm/{id} | NA | NA |

## Using the above pattern, the following endpoints can be used:
* Scenarios: /farms/{farmId}/scenario
* Equipment inventory: /farm/{farmId}/scenario/{scenarioId}/inventoryequipment
* Infrastructure inventory: /farm/{farmId}/scenario/{scenarioId}/inventoryinfrastructure
* Consumables inventory: /farm/{farmId}/scenario/{scenarioId}/inventoryconsumable
* IPCC carbon footprint: /farm/1/scenario/1/farmfootprintipcc
* Land Unit: /farm/{farmId}/scenario/{scenarioId}/landunit
* Management: /farm/{farmId}/scenario/{scenarioId}/landunit/{landunitId}/management
* Farm event: /farms/{farmId}/scenarios/{scenarioId}/landunit/{landunitId}/management/{managementId}/farmevent

## To get input items:
| Method | Endpoint | Returns |
| --- | --- | --- |
| GET | /farmequipment | FarmEquipments |
| GET | /farmequipment/{id} | FarmEquipment |
| GET | /farminfrastructure | FarmInfrastructures |
| GET | /farminfrastructure/{id} | FarmInfrastructure |
| GET | /farmresource | FarmResources |
| GET | /farmresource/{id} | FarmResource |
| GET | /farmoperation | FarmOperations |
| GET | /farmoperation?processtype={processtype} | FarmOperations |
| GET | /farmoperation/{id} | FarmOperation |

## There are some special method calls:
* To update scenario progress: | PATCH | farms/{farmId}/scenario/{scenarioId}?StepsCompleted={stepsCompleted}

## To calculate carbon footprints:
* To get total inventory footprints: | GET | /farms/{farmId}/scenario/{scenarioId}/footprint/{footprintType} | footprintType = {"InventoryConsumable", "InventoryEquipment", "InventoryInfrastructure"}
* To calculate a scenarios footprint: | PATCH | /farms/{farmId}/scenario/{scenarioId}/calculateFootprint
* To run a scenario using the field simulation (CropSyst): | PATCH | /farms/{farmId}/scenario/{scenarioId}/run