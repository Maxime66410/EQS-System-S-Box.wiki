# Known Limitations

These are things worth knowing if you build on top of the project. They were found by reading the code. Feel free to fix them in your fork.

## A query can fail when no point scores well

Points with a score of 0.1 or less are removed. If every point is removed, picking a point fails with an exception and the agent doesn't move. This happens when the best score of the query is 0 or below, for example with your own tests if they all return 0.

## DistanceTest can return negative scores

The score keeps going down past twice the desired distance, so far points get a negative score. This can pull the average down more than expected when the radius is much bigger than the desired distance.

## RadiusOverride also changes the scores

`OverrideRadius` is added to the `Tests` list like a real test, and its score is the radius itself, for example 500. That big value is added to every point, which makes all points look almost equally good after normalization. Queries with `RadiusOverride` still avoid invalid points, but they pick among the valid ones almost at random instead of favoring the best.

## TargetEntityTest is not between 0 and 1

Its score is `2 / distance`, which is very small for far points and can go above 1 for very close ones. Since the visibility and distance tests are removed when it is used, this mostly affects custom setups that mix it with other tests.

## FlatnessTest is expensive

It creates a new editor scene for every point it checks. Fine for a few points, slow for big queries.

## Some parameters log a warning

`VisibilityOrigin` and `DesiredDistance` work, but they also log an "Unknown custom parameter" warning in the console.

## The panel sends a test parameter by default

Clicking **Send Custom Task** before typing anything sends a placeholder parameter called `test`. It only logs a warning and runs a normal query.

## CitizenAnimationHelper is required

If the agent has a `NavMeshAgent` but no `CitizenAnimationHelper`, the query fails when it tries to start the run animation.
