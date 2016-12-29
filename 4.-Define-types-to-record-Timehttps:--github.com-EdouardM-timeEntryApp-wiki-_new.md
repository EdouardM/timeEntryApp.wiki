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
