# API Reference

Everything here belongs to the `EqsQuery` component, in the `Sandbox` namespace.

## Properties

* `bDebugMode` (bool) shows the [[Debug Mode]] overlay. Default is `false`.
* `bUse2D` (bool) generates points in a circle when on, in a sphere when off. Default is `true`.
* `Radius` (float, 0 to 500) is the search radius. Default is `100`.
* `Step` (float, 1 to 50) is the distance between two points. Default is `10`.
* `DesiredDistance` (float, 1 to 500) is used by the default distance test. Default is `50`.
* `minScoreThreshold` (float, 0 to 1) is the lowest score a point needs to be picked. Default is `0.8`.
* `StopDistance` (float, 1 to 50) is how close the agent gets to its destination before stopping. Default is `30`.
* `Tests` (List of EqsTest) holds the tests of the current query.
* `Origin` (Vector3) is the center of the query. It follows the agent every frame.
* `NewLocationToMove` (Vector3) is the point the agent is walking to.

## Running queries

### CallRequest

```csharp
void CallRequest( VisibilityTest visibilityTest = null, DistanceTest distanceTest = null, Dictionary<string, object> customParams = null )
```

Stops the agent, runs a new query and sends the agent to the chosen point. This is the method you want most of the time.

### ExecuteQuery

```csharp
void ExecuteQuery( VisibilityTest visibilityTest = null, DistanceTest distanceTest = null, Dictionary<string, object> customParams = null )
```

Same as `CallRequest` without stopping the agent first. It clears the `Tests` list and rebuilds it from the arguments and the [[Custom Parameters]].

### Execute

```csharp
List<(Vector3 Point, float Score)> Execute()
```

Generates and scores the points with the current `Tests` list and returns them. It does not move the agent and does not touch the list of tests, which makes it the right method for your own tests.

## Controlling the agent

* `StopAgent()` stops the agent where it is.
* `StopAllTask()` stops the agent and clears the `Tests` list.
* `DeleteSpecificTask( EqsTest task )` removes one test from the list.
* `GetTests()` returns the `Tests` list.

## Cache

Each query run with `ExecuteQuery` or `CallRequest` saves the chosen point and its score.

* `GetCachedResults()` returns all saved results.
* `GetLastCachedResult()` returns the last one.
* `ClearCache()` empties the list.
