
WATLAS sometimes has difficulty tracking birds on the mudflats, but not in flight, leading to missing data between flight trajectories. The `funcInferResidence` fills in gaps which satisfy certain parameters with aritifical (inferred) localisations:

1. The duration of the missing data is greater than the threshold `infPatchTimeDiff`.
2. The distance between the start and end points of the missing-data phase is less than `infPatchSpatDiff`.

The inferred localisations all have an X and Y coordinate value that is the mean of the start and end points of the missing data phase. The time assigned to each point is from a linear sequence with an interval of 3s, starting from the last location before the missing data phase. The residence time assigned to them is the minimum required to be considered a residence point (see next function). All inferred points are clearly marked 'inferred' in the resulting data frame.