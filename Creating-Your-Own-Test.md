# Creating Your Own Test

A test is a small class that inherits from `EqsQuery.EqsTest` and returns a score for a point. A score of 1 means the point is great and 0 means it is useless.

## Example

This test prefers points that are higher than 50 units.

```csharp
public class HeightTest : EqsQuery.EqsTest
{
	public override float GetScore( Vector3 point )
	{
		return point.z > 50f ? 1.0f : 0.0f;
	}
}
```

You can give it a weight and a priority like any other test.

```csharp
var test = new HeightTest { Weight = 2.0f, Priority = 1 };
```

## Using it

`CallRequest()` and `ExecuteQuery()` clear the `Tests` list before they run, so your test would be removed. Fill the list yourself and call `Execute()` instead.

```csharp
var eqs = GameObject.GetComponent<EqsQuery>();

eqs.Tests.Clear();
eqs.Tests.Add( new EqsQuery.VisibilityTest( eqs.WorldPosition ) );
eqs.Tests.Add( new EqsQuery.FlatnessTest() );
eqs.Tests.Add( new HeightTest { Weight = 2.0f } );

var results = eqs.Execute();
```

`Execute()` returns every point with its score, already normalized and filtered. It does not move the agent, so you decide what to do with the results. For example, take the best point and send the agent there with its `NavMeshAgent`.

```csharp
var best = results.OrderByDescending( p => p.Score ).First();
GameObject.GetComponent<NavMeshAgent>().MoveTo( best.Point );
```

## Tips

* Keep scores between 0 and 1 so they mix well with the other tests.
* `GetScore` runs once per point, so keep it light. Many traces per point will slow down big queries.
