# Tests

A test looks at one point and returns a score. Every test inherits from `EqsQuery.EqsTest` and has two properties:

* `Weight` sets how much the test counts. Default is `1`.
* `Priority` also multiplies the importance of the test, and the tests with the highest priority must pass for a point to be picked. Default is `1`.

See [[How the EQS Works]] for how the scores are combined.

## VisibilityTest

```csharp
new VisibilityTest( origin )
```

Checks that the point can be seen from `origin` and that there is ground under it.

* It casts a ray from the origin to the point. If something is in the way, the score is 0.
* Then it casts a ray 10 units down from the point. If it hits the ground, the score is 1, otherwise 0.

This keeps the agent away from points behind walls or above the void.

## DistanceTest

```csharp
new DistanceTest( origin, desiredDistance )
```

Prefers points at a given distance from `origin`.

* A point exactly at `desiredDistance` gets 1.
* The score goes down the further the point is from that distance.
* At the origin or at twice the desired distance, the score is 0.

## TargetEntityTest

```csharp
new TargetEntityTest( targetObject )
```

Prefers points close to a GameObject. The score is `2 / distance` to the target, so the closer the better.

When this test is in a query, the visibility and distance tests are removed so the agent focuses on reaching the target.

## FlatnessTest

```csharp
new FlatnessTest()
```

Prefers flat ground. It casts a ray 10 units down from the point and gives 1 if the ground faces up, otherwise 0.

This test is not added by the query system on its own. You have to add it yourself, see [[Creating Your Own Test]].

## OverrideRadius

```csharp
new OverrideRadius( radius )
```

This one is not a real test. It is used by the `RadiusOverride` parameter to change the search radius of a query. See [[Known Limitations]] for its side effect on scores.
