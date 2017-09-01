The following are examples of datatypes used by the Web API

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

## Scenario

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

## Equipment Inventory
``` javascript
{
	"InventoryEquipmentId": 1,
	"ScenarioId": 1,
	"Scenario": null,
	"FarmEquipmentId": 2,
	"FarmEquipment": {
		"FarmEquipmentId": 2,
		"Name": "Machinery, tillage",
		"Description": "Tillage machinery refers to farm implements and machines used for such heavy work as soil tillage.  Machinery in this category is made from high-grade steel and is built to withstand substantial hard use. Fuel burned in operating this equipment needs to be added in the \"Consumables\" section of the Farm Inventory.",
		"Documentation": "Bochu et al 2013",
		"Unit": "lb",
		"ProductionGwp100a": 1.657
	},
	"Name": "foo",
	"Quantity": 127.86795999999998,
	"ManufacturedYear": 1983,
	"EndOfLifeYear": 2019,
	"Footprint": 585.1148342027999,
	"FootprintUnitAbriv": "lbCO2e",
	"FarmOperations": null
}
```

## Infrastructure Inventory
``` javascript
{
	"InventoryInfrastructureId": 1,
	"ScenarioId": 1,
	"Scenario": null,
	"FarmInfrastructureId": 21,
	"FarmInfrastructure": {
		"FarmInfrastructureId": 21,
		"Name": "building-Pole_Building-Wood-Gravel-2",
		"Description": "A pole building, with wood siding, gravel floor, and 2 open sides",
		"Documentation": "A pole building, with wood siding, gravel floor, and 2 open sides",
		"Unit": "ft2",
		"ProductionGwp100a": 21.24594164
	},
	"Name": "shed",
	"Quantity": 1199.99832204,
	"ManufacturedYear": 2006,
	"EndOfLifeYear": 2020,
	"Footprint": 5792.7429256391,
	"FootprintUnitAbriv": "lbCO2e"
}
```

## Consumables Inventory
``` javascript
{
	"InventoryConsumableId": 1,
	"ScenarioId": 1,
	"Scenario": null,
	"FarmResourceId": 21,
	"FarmResource": {
		"FarmResourceId": 21,
		"Name": "Rabbit manure",
		"Description": "1 lb = 0.4536 kg  1030 lbs/cubic yd;  618 kg/cubic meter",
		"Documentation": "Typical processing, including energy used in drying and transportation of finished product. Nemecek and Kagi 2007",
		"Unit": "lb",
		"ResourceType": "Biomatter",
		"ProductionGwp100a": 0.10599,
		"FilePath": "biomatter/rabbit_manure.CS_biomatter",
		"OrganicNitrogenPercentDryMass": 3,
		"PercentOfMassThatIsDry": 91,
		"IsMaturitySignificant": null
	},
	"Quantity": 54.999889727199992,
	"Footprint": 5.8294383121859275,
	"FootprintUnitAbriv": "lbCO2e"
}
```

## IPCC Carbon Footprint
```javascript
{
    "ScenarioId": 1,
    "Scenario": null,
    "SomInitial": 20,
    "SomFinal": 25,
    "YearInitial": 1983,
    "YearFinal": 2015,
    "NitrogenAdded": 600,
    "NitrogenAddedUnitAbriv": "kg",
    "FootprintUnitAbriv": "kgCO2e",
    "Footprint": -25076.602,
    "FootprintSom": -25918.75,
    "FootprintNitrogen": 842.148
}
```

## Land Unit
```javascript
{
	"LandUnitId": 1,
	"Name": "Farm",
	"Description": "Yup",
	"Unit": "ha",
	"Quantity": 2,
	"Latitude": 42.179688196659619,
	"Longitude": -111.2969970703125,
	"ScenarioId": 1,
	"Scenario": null,
	"SoilCarbonChange": -295.2572021484375,
	"SoilCarbonUnitAbriv": "kg/ha",
	"NitrousOxideEmission": 0.18913246412557783,
	"NitrousOxideEmissionUnitAbriv": "kg/ha",
	"IrrigationApplied": 0,
	"IrrigationAppliedUnitAbriv": "mm",
	"NitrogenLeaching": 21.493251830339432,
	"NitrogenLeachingUnitAbriv": "kg/ha",
	"NitrogenApplied": 2.9892001152038574,
	"NitrogenAppliedUnitAbriv": "kg/ha",
	"AmmoniaNitrogenVolatilizatioin": 0,
	"AmmoniaNitrogenVolatilizatioinUnitAbriv": "kg/ha",
	"Footprint": 1171.1956749441131,
	"FootprintUnitAbriv": "kgCO2e/ha",
	"SoilEmissionsFootprint": 88.487514665792844,
	"IrrigationAppliedFootprint": 0,
	"Managements": null
}
```

## Management
```javascript
{
	"ManagementId": 1,
	"LandUnitId": 1,
	"LandUnit": null,
	"DateOfEmergence": 1101,
	"DateOfMaxCanopyCover": 1114,
	"DateOfMaturity": 0,
	"DoesIrrigate": false,
	"RelativeYear": 1,
	"FarmResourceId": 34,
	"FarmResource": null,
	"FarmEvents": null
}
```

## Farm Event
```javascript
{
   "FarmEventId":16091,
   "Date":107,
   "RelativeYear":1,
   "ManagementId":1,
   "Management":null,
   "FarmOperationId":66,
   "FarmOperation":{
      "FarmOperationId":66,
      "Name":"Cultipacker, roller",
      "Description":"Consists of an inline gang of ridged rollers followed by one or more rows of staggered field cultivator shanks, followed by a second row of ridged rollers.",
      "DieselLPerHa":5.7994528626,
      "AverageSpeedKph":9.66,
      "TractorWeightKg":3000.0,
      "TractorLifeSpanHr":7000.0,
      "ImplementWeightKg":1000.0,
      "ImplementLifeSpanHr":1000.0,
      "StorageAreaSquareMeter":10.0,
      "TimeOfOperationHrPerHa":0.690131124913734,
      "FarmProcessTypes":[
         {
            "FarmProcessTypeId":"TillageProcess",
            "FarmOperations":[

            ]
         },
         {
            "FarmProcessTypeId":"UseMachineryProcess",
            "FarmOperations":[

            ]
         }
      ]
   },
   "FarmProcesses":[
      {
         "FarmProcessId":31926,
         "FarmEventId":16091,
         "FarmResourceId":null,
         "FarmResource":null,
         "ResourceQuantity":null,
         "ProcessType":"TillageProcess",
         "DoesTerminateCrop":false,
         "PercentBiomassLiving":null,
         "PercentBiomassRemoved":null,
         "PercentBiomassResidue":null
      },
      {
         "FarmProcessId":31927,
         "FarmEventId":16091,
         "FarmResourceId":null,
         "FarmResource":null,
         "ResourceQuantity":null,
         "ProcessType":"UseMachineryProcess",
         "DoesTerminateCrop":false,
         "PercentBiomassLiving":null,
         "PercentBiomassRemoved":null,
         "PercentBiomassResidue":null
      }
   ]
}
```

## Farm Equipment
```javascript
{
	"FarmEquipmentId": 1,
	"Name": "Machinery, general",
	"Description": "General machinery refers to farm implements and machines used for lighter chores such as mowing or spreading fertilizer.  Machinery in this category is made from lower-grade or lighter steel than that used in tillage machinery. Fuel burned in operating this equipment needs to be added in the \"Consumables\" section of the Farm Inventory.",
	"Documentation": "Bochu et al 2013",
	"Unit": "lb",
	"ProductionGwp100a": 1.641
}
```

## Farm Infrastructure
```javascript
{
    "FarmInfrastructureId": 2,
    "Name": "Greenhouse, glass walled",
    "Description": "Glasshouse with non-reinforced concrete floor.  Area to enter is the footprint of the greenhouse.",
    "Documentation": "Typical glasshouse in the NW with non-reinforced concrete slab and drainage with glass windows and roof. Lifetime of the building is 50 years.",
    "Unit": "ft2",
    "ProductionGwp100a": 28.11588
}
```

## Farm Consumable/Resource
```javascript
{
    "FarmResourceId": 1,
    "Name": "Electricity (general USA)",
    "Description": "Enter kWh used in a year",
    "Documentation": "Hillier et al 2011",
    "Unit": "kWh",
    "ResourceType": "Energy",
    "ProductionGwp100a": 0.576,
    "FilePath": null,
    "OrganicNitrogenPercentDryMass": null,
    "PercentOfMassThatIsDry": null,
    "IsMaturitySignificant": null
}
```

## Farm Operation
```javascript
{
    "FarmOperationId": 2,
    "Name": "Aerator, field surface, ground driven",
    "Description": "AerWay tool .  5 degree gang angle setting.  Ground driven  8\" knife-tines mounted on a rotating shaft pulled across the soil, punch holes and shatter soil sideways as the blades rotate out of the soil.  Little inversion or residue burial.",
    "DieselLPerHa": 4.2092803035,
    "AverageSpeedKph": 9.66,
    "TractorWeightKg": 3000,
    "TractorLifeSpanHr": 7000,
    "ImplementWeightKg": 1000,
    "ImplementLifeSpanHr": 1000,
    "StorageAreaSquareMeter": 10,
    "TimeOfOperationHrPerHa": 0.690131124913734,
    "FarmProcessTypes": [
        {
            "FarmProcessTypeId": "TillageProcess",
            "FarmOperations": []
        },
        {
            "FarmProcessTypeId": "UseMachineryProcess",
            "FarmOperations": []
        }
    ]
}
```
