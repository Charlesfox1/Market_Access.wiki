# Market Access / Market Potential Analysis

## Objective 
The objective of this analysis is to identify, for a range of origin points, what their accessibility relationship is to all of the destination points. The assessed trips can be by car, by bicycle, or on foot. 

## Definitions
‘Market access’ is a measure of accessibility from one origin to all destinations, based purely on time. The outcome of this analysis is often visualized as an ‘isochrone’, centered on a given origin point. Isochrones depict how far away from the origin you can move, in all directions, within a certain time frame. (E.g. 1 hour).

‘Market potential’ can be assessed by weighting all potential destinations by a factor designed to represent their attractiveness to the origin point. In the context of performing commercial site selection, such factors might include GDP per capita or population (positively related), or the number of other firms (negatively related). 
We refer to each origin – destination pair as an ‘O-D’ pair, and the matrix of travel times from all origin points to all destination points as an ‘O-D matrix’. An example of such a matrix is given below for five origin and destination points, A to E: 

![](https://static1.squarespace.com/static/59e00d33197aea1a0ab61282/t/59e3c24bb07869a85b1cd9ee/1508098663663/odmatrix.png?format=1000w)
 
Image credit: https://ira.mit.edu/blog/agent-based-visualization 

## Where in the Project Cycle does this fit?
This type of analysis is well suited for the project design phase. In particular, it is excellent for comparing potential sites for an intervention. By quantifying the current state of accessibility from various origins with respect to a goal, it allows the user to directly appraise one site versus another, and even identify the optimal site from a large population of potential sites. 

It is not so well suited to monitoring and evaluation because it uses the Open Street Map (OSM) network as the road network dataset. To see this, take the example of a road project. In order for a project to be represented on OSM, it must be manually added to the dataset by a user. The market accessibility would need to be calculated before and after the addition of the road to the dataset in order to detect a change (as represented, presumably, by shorter journeys for some O-D pairs). 

## Methodology: Market Access
The code draws extensively on the APIs that are now freely and commercially available to calculate travel times against the Open Street Map road network. 
It is pre-programmed to access three separate APIs, all of which return a travel time matrix, in seconds:
-	Open Source Routing Machine (OSRM)
-	Mapbox’s Matrix API 
-	Mapbox Traffic  – provides travel times between O-D pairs adjusted for traffic. This is a blend of current traffic and average historical traffic conditions. 

The three APIs have a very similar structure, as represented below: 
/directions-matrix/v1/{**profile**}/{**coordinates**}&{**sources**}&{**destinations**}

Each element will be dissected in turn: 

{**profile**} – This determines whether the speeds returned are for walking, cycling or driving.  

{**coordinates**} – This is the list of input coordinates, to include both sources and destinations. An input coordinate is entered in WGS 1984, longitude; latitude format; entries are separated by semi colons, and coordinate pairs by commas. There are certain limitations in terms of the input list length for each API, but the tool takes care of this. 

{**sources**}&{**destinations**} – These are the index numbers of the list of input {coordinates} which denote whether a coordinate pair is a source, a destination, or both. In many cases, the origins and destinations will not be the same (e.g. when assessing accessibility from villages to health clinics, or from individual buildings to green spaces).  In order to build up a square -shaped O-D matrix, it is therefore necessary to separate out both origins and destinations in the requests. In the example below, only the 1st and 3rd pair of coordinates are treated as sources, whilst all three coordinates are treated as destinations. In this example, the API call would return a 2x3 O-D matrix. 
"https://api.mapbox.com/directions-matrix/v1/mapbox/cycling/-122.42,37.78;-122.45,37.91;-122.48,37.73?sources=0;2&destinations=all&{token}”

### Tiling

The limit of the APIs is a maximum of 25 input coordinates per request (10 for the Traffic API). This means that the maximum size square-shaped matrix that can be generated, for distinct origins and destinations, is a 12 x 12 matrix (144 travel time pairs returned).

Many of our use cases require more than 12 origins or destinations. As such, the key innovation is the ability to use the APIs to generate massive O-D matrices, of any scale. The algorithm uses the following process tree: 
1.	Take a set of 12 origin destinations, and hold these constant. 
2.	Calculate the O-D matrix for these 12 origins to the first 12 destinations
3.	Move to the next batch of 12 destinations and repeat step 2 until the travel time to all destinations is calculated;
4.	Move to the next batch of 12 origins and repeat steps 1 - 3 until the matrix is filled in for all origins. 

This is easiest visualized as a chessboard – where the algorithm is moving horizontally _across_ all destinations, before moving _down_ to the next ‘row’ of origins