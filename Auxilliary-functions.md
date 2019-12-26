
### Getting residence patch data

The `sf` class object generated above can be stripped of the underlying point locations using `funcGetPatchData`, or conversely, the spatial object can be removed to return the component points with associated patch summary data.

### Fast functions for patch distances

There are three functions that are used in the main methods that implement fast distance calculations, with the caveat that Euclidean space is assumed. These are `funcDistance` for distances between consecutive points, `funcBwPatchDistance` for distances between any two points, and typically used for between patch distances, and `funcPatchTraj` to convert the linear path between patches (last point of _N_ to first point of _N+1_) into `sf MULTILINESTRING` objects for mapping.