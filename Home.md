# Time Entry App Description:

## Goal

Follow up the time taken by staff on production lines.

Create a database of times to make sure all activities are recorded in a day, no lost time. (Payroll control)

Time records are used to calculate production performance indicators (KPI) consisting in real times to produce items compared to objectives.

Both equipment use time and labour time are tracked.

## Use cases

* Login to application and browse

* Record Time Sheets for Production Lines (One mode of entry)

Records concern Machine & Labour Time, mostly with some Event with no labour
Users create records of time spent and store them in the app database, with detailed information including: 
    * Productive time recorded against Work Order
    * Unproductive time recorded against Events
    * Record Detailed information about specific Events to feed a DB

* Record Time Sheets for Individual people (Other mode of entry)
Records concern Labour Time Only covering:
    * Productive time recorded against Work Order
    * Unproductive time recorded against Events 
    (Some events are affected to ShopFloor instead of WorkCenter)

* Modify already existing record of time
* Some authorized use can validate time recorded
* Maintenance of static data
* Administration of user access & roles
* Export the time record to a csv file format to an interface to ERP
* Record objectives of time
* Display visualization of the results, easy to print and show in the shop floor

