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
//We define one case Discriminated union to validate data
type ShopFloor = ShopFloor of string
type ShopFloorInfo =
{
    Site : Site
    ShopFloor : ShopFloor
}
```
Workcenter reference Shopfloor: 

type WorkCenter = WorkCenter of string
type Hour = Hour of uint32
type WorkCenterInfo =
{
WorkCenter : WorkCenter
ShopFloorInfo : ShopFloorInfo
StartHour : Hour
EndHour : Hour
}


One Work Center carries the following information:

    Shop Floor it belongs to

    Code

    First Hour of work (5am)

    Duration of day of work

One Activity carries the following information:

    Code

    Machine Time or Labour Time

    Linked Activity for the other time type

    Allow to record with nb people equal to 0

    Require to record additional information (breakdown)

Machine are carrying the following information:

    Machine name

    ShopFloor it is located