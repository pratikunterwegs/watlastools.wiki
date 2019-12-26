
The individual trajectory retaining only the presumed residence points is clustered into groups based on spatial and temporal proximity using `funcGetResPatch`. Summary statistics on these 'residence patches' form the major output of this package.

The procedure adopted here is as follows:

1. The distance between consecutive locations is calculated, and compared against 2 * `bufferSize`, which has a default value of 10m [^1]. Points within 20m of the previous point are clustered together.
2. The function counts the number of locations in each of these preliminary clusters, and removes entire clusters which have fewer than `minFixes` locations.

3. The first, last, and mean value of time, X coordinate, Y coordinate, and residence time of each of the clusters is counted. These are used to assess spatio-temporal independence between successive clusters as follows:
    1. The time between the last timestamp of cluster _N_ and the first timestamp of _N+1_ is compared against `tempIndepLim` [^2].
    2. The distance between the last position of cluster _N_ and the first position of _N+1_ is compared against `spatIndepLim` [^2].
    3. The absolute difference in mean residence times between _N_ and _N+1_ is compared against `restIndepLim`.
    4. If any of the three comparisons satisfies a greater-than predicate, the clusters are considered independent.
    5. If not, cluster _N+1_ is merged with _N_.

4. These merged clusters are called residence patches, and the first, last, and mean of each of the following are calculated: _time, X coordinate, Y coordinate, time since high tide, and residence time_.

5. Spatial metrics are added in the form of the _distance in the patch_ (the distance between successive points classified into a residence patch), and the _displacement in a patch_ (the linear distance between the first and last coordinates), and _distance between patches_ for successive patches only.

6. Quality metrics are added: the _number of locations_, _duration_, and _proportion of fixes_ in a patch.

7. The patches are converted into `sf` based spatial polygons by constructing and dissolving buffers of `bufferSize` around each point. From these, _patch area_ and _circularity_  measures are added. The Polsby-Popper metric of roundness [(Polsby and Popper. 1991)](https://pdfs.semanticscholar.org/0524/95555a23d961a674ccf1c82ceb475ac21821.pdf) is used: _4 * pi * patch area / patch perimeter squared_. A perfect circle would have a value of 1.0 using this method.

8. A column for patch _type_ is added, indicating whether the patch consists only of empirical `real` points, `inferred` points, or `mixed` points.

9. Finally, patches with a mean _time since high tide_ outside the tidal limits specified in `tideLims` are removed, the remaining patches are renumbered, and the resulting `sf` object is returned.