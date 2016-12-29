 # Definition of one User

One user is identified by his login. One user can access all sites or he is authorized to access a list of sites: 
```fsharp
type SiteAccess = | AllSites | SiteList of Site list
```
In the app we create authorization levels and give one to every profile / user to determine what he can do (Capability).
```fsharp
type AuthLevel = | User | KeyUser | Admin
```
One User record carries the following information: 
* Login
* Name 
* Access
* Authorization Level

This is translated directly in F#:
```fsharp
type Login = Login of string
type UserName = UserName of string
type User =
{
    Login : Login
    Name : UserName
    SiteAccess : SiteAccess
    Level : AuthLevel
}
```