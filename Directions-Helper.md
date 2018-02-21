This class will help you to find directions from an Origin to destination

# `GetDirections()`
Get Directions from a Origin to a Destination
How to use : 

`var dir = await GetDirections(Origin, Destination);`

In this way you will get directions in Driving mode by default from pointed origin to destination

`await GetDirections(Origin, Destination, DirectionModes.walking);`

In this way you set to get directions for walking mode.

`await GetDirections(Origin, Destination, DirectionModes.walking, new List<BasicGeoposition>()`
`{`
    `new BasicGeoposition(){...},`
    `new BasicGeoposition(){...},`
    `new BasicGeoposition(){...},`
`});`

by this way you will get directions in walking mode but you set that you want to see some other places in your route. If we name Origin Point as A and Destination as B so we want to go from A to C, D, E and last B as our final destination.

# `GetDirectionAsRoute()`
Create a MapPolyLine from GetDirections() result and select FirstOrDefault route to show on map control
How to use : 

`GetDirectionAsRoute(GetDirectionsResult, Colors.DarkRed);`

In this way you will get a MapPolyLine of the FirstOrDefault route to show it on map. The MapPolyLine color will be DarkRed as we defined. 

`GetDirectionAsRoute(GetDirectionsResult.routes[0], Colors.DarkRed);`

When there's more than 1 route suggested you can select that witch route you want to get as MapPolyLine .

# `GetDistance()`
This will return you the distance of your origin to the destination point (+WayPoints if any) in meters 
How to use : 

`GetDistance(GetDirectionsResult.routes[0]);`

# `GetTotalEstimatedTime()`
This will return you the estimated time to get from your origin to the destination point (+WayPoints if any) in minutes.
How to use : 

`GetTotalEstimatedTime(GetDirectionsResult.routes[0]);`

# `DecodePolylinePoints()`
No need to use this method. It automatically fired on GetDirectionAsRoute()