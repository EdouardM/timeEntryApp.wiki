# Definition of reference data: 
User should be able to create and maintain static data such as
* Site
* Shop Floor
* Work Center
* Machines
* Activities

Site, Shopfloor and Work centers have a hierarchical relationship. 

Definition of site: 
```fsharp
type Site = Site of string
```
Shopfloor carries the site it belongs to: 
```fsharp
//We define one case Discriminated union to ensure we don't forget validation of data 
type ShopFloor = ShopFloor of string
type ShopFloorInfo =
{
    Site : Site
    ShopFloor : ShopFloor
}
```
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
To handle time declaration we will need a type to compute a duration : 
```fsharp
type Duration =
{
    StartTime : DateTime
    EndTime : DateTime
}
with
    //Get a timespan between start and end times
    member x.Duration = x.EndTime - x.StartTime
    //Converts a span into a decimal number of hours
    member x.ToHr =
        let minutes = (float x.Duration.TotalMinutes)
        System.Math.Round(minutes / 60., 4)
```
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

Activities are defined by site. They can be attributed to ShopFloor instead of WorkCenter. 

There can be list of valid Shopfloors / WorkCenters where it is allowed to record one activity. Otherwise it allowed for all Shopfloor / WorkCenter
```fsharp
type SiteAccess       = 
    | AllSites
    | SiteList of Site list

type ShopfloorAccess  = 
    | AllShopFloors  
    | ShopfloorList of Shopfloor list

type WorkCenterAccess = 
    | AllWorkCenters 
    | WorkCenterList of WorkCenter list

type RecordLevel = 
    | Shopfloor of ShopfloorAccess
    | Shopfloor

```


One Activity carries the following information:
* Code
* Machine Time or Labour Time
* Linked Activity for the other time type
* Allow to record with nb people equal to 0
    Require to record additional information (breakdown)
