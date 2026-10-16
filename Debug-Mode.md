# Debug Mode

Turn on `bDebugMode` on the component, check **Debug Mode** in the settings window, or pass `DebugMode,true` as a [[custom parameter|Custom Parameters]].

![Debug overlay](https://raw.githubusercontent.com/Maxime66410/EQS-System-S-Box/main/.github/assets/Banner.png)

## After each query

Every scored point shows up for 2 seconds as a small sphere with its score written above it. The color goes from red for a low score to green for a high one.

## All the time

* a green box around the agent
* a green line from the agent to its destination
* a yellow sphere on the destination
* the distance to the destination in blue
* the destination position in yellow above the agent
* the NavMesh path in red
* the list of active tests above the agent, with their score at the agent position, weight, priority and weight times priority

The console also logs each custom parameter of a query when debug mode is on.
