# Definition of reference data: 
User should be able to create and maintain static data such as
* Site
* Shop Floor
* Work Center
* Machines
* Activities

Site, Shopfloor and Work centers have a hierarchical relationship. 

## Definition of one Site: 
```fsharp
//We define one case Discriminated union to ensure we don't forget validation of data 
type Site = Site of string
```
## Definition of one Shopfloor: 
Shopfloor carries the site it belongs to: 
```fsharp
type ShopFloor = ShopFloor of string
type ShopFloorInfo =
{
    Site : Site
    ShopFloor : ShopFloor
}
```
## Definition of one WorkCenter: 
Workcenter reference Shopfloor it belongs and it holds the data to define the time span of one work day. 
```fsharp
type WorkCenter = WorkCenter of string

//Safe type to validate hours between 0 and 23:
type Hour = Hour of uint32

type WorkCenterInfo =
{
    WorkCenter : WorkCenter
    ShopFloorInfo : ShopFloorInfo
    StartHour : Hour
    EndHour   : Hour
}
```
## Definition of one Machine:
Machine are carrying the following information:
* Machine name
* ShopFloor where it is located

```fsharp
type Machine = Machine of string
type MachineInfo =
{
    ShopFloorInfo : ShopFloorInfo
    Machine : Machine
}
```
## Definition of one Activity:
Activities are defined by site. 

They can be attributed to one ShopFloor or to one WorkCenter. There can be list of valid Shopfloors / WorkCenters where it is allowed to record one activity. Otherwise it is allowed for all.

```fsharp
type ShopfloorAccess  = 
    | AllShopFloors  
    | ShopfloorList of Shopfloor list

type WorkCenterAccess = 
    | AllWorkCenters 
    | WorkCenterList of WorkCenter list

type RecordLevel = 
    | Shopfloor  of ShopfloorAccess
    | WorkCenter of WorkCenterAccess
```
Actvities are focused linked to one type of Time : Machine or Labour time. 
Most activities involve recording of both types of time so there are link between activities. 
Some activities only allow recording of time of one type in this case they do not link to another activity.
* Machine Time
* Labour Time



One Activity carries the following information:
* Code
* Machine Time or Labour Time
* Linked Activity for the other time type
* Allow to record with nb people equal to 0
    Require to record additional information (breakdown)
