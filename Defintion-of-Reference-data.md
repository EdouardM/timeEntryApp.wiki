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
    WorkDay   : Hour
}
```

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