# Setting Up an Agent

The quickest way is to drop `Assets/Prefab/eqsagent.prefab` in your scene. It already has everything below.

## Required components

Your agent GameObject needs these three components:

* `EqsQuery` which runs the queries
* `NavMeshAgent` which moves the agent
* `CitizenAnimationHelper` which animates the citizen model

Both `NavMeshAgent` and `CitizenAnimationHelper` are required. If one of them is missing, an error shows up in the console when the agent spawns and queries will not work.

## NavMesh

The agent walks on the NavMesh, so your scene needs one. Make sure the ground around the agent is covered by it.

## Control panel

If you want the in game panel, add a `ScreenPanel` with the `Eqscontroller` component. Then either set its `TargetEqs` property to your agent, or give your agent the `eqsentity` tag and the panel will find it when the game starts.

## Running a query from code

```csharp
var eqs = GameObject.GetComponent<EqsQuery>();
eqs.CallRequest();
```

`CallRequest()` stops the agent, runs a new query and sends the agent to the chosen point. See [[Custom Parameters]] to tune it and [[API Reference]] for everything else.

## What happens while the agent moves

* Once per second, the agent checks if it moved. If it moved less than 0.1 units, it is considered stuck and stops.
* When it gets closer than `StopDistance` to its destination, it stops.
* In both cases, if the query was about a target object and the agent is still more than `StopDistance` plus 20 units away from it, a new query runs automatically to get closer.
