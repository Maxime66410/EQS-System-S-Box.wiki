# Custom Parameters

Custom parameters let you change what a query looks for. Pass them as a dictionary to `CallRequest()` or `ExecuteQuery()`.

```csharp
eqs.CallRequest( null, null, new Dictionary<string, object>
{
	{ "Priority", "High" },
	{ "TargetObjectWithTag", "crowbar" },
	{ "RadiusOverride", 500.0f },
	{ "DebugMode", true }
} );
```

The first two arguments let you pass your own `VisibilityTest` and `DistanceTest`. With `null`, the default ones are used.

## List

### VisibilityOrigin (Vector3)

Adds a second visibility test from another position. Useful to find spots visible from a point of interest.

### DesiredDistance (float)

Adds a distance test with another distance than the one set on the component.

### Priority (string)

Can be `High`, `Medium` or `Low`. It adds an extra distance test with a matching weight and priority:

* `High` gives weight 2 and priority 3
* `Medium` gives weight 1 and priority 2
* `Low` gives weight 0.5 and priority 1

`TargetObject`, `TargetObjectWithTag` and `RadiusOverride` also use that priority level when they come after `Priority` in the dictionary.

### TargetObject (GameObject)

Sends the agent toward this object. The visibility and distance tests are removed for this query.

### TargetObjectWithTag (string)

Same as `TargetObject`, but finds the closest object that has this tag.

### RadiusOverride (float)

Uses this search radius instead of `Radius` for this query.

### DebugMode (bool)

Turns the [[Debug Mode]] overlay on or off.

## In the control panel

Type parameters in the Custom Task box as `Key,Value`. The value type is guessed from the text:

* `true` or `false` becomes a bool
* a whole number like `500` becomes an int
* a number with `f` like `500f` becomes a float
* `Vector3(0,0,0)` becomes a Vector3
* anything else stays a string

So write `RadiusOverride,500f` and not `RadiusOverride,500`, because an int is not accepted where a float is expected.
